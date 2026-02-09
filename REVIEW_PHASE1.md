# Phase 1: Technical Assessment — fuser (v0.16.0)

## A. Architecture

### High-level structure

```
┌──────────────────────────────────────────────────────────┐
│  User code (implements Filesystem / AsyncFilesystem)     │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│  High-Level API Layer                                    │
│  lib.rs: Filesystem trait, FileAttr, KernelConfig        │
│  reply.rs: ReplyEntry, ReplyData, ReplyDirectory, ...    │
│  request.rs: dispatch logic (Filesystem → ll::Operation) │
│  session.rs: Session, BackgroundSession, event loop      │
│  notify.rs: Notifier, PollNotifier                       │
│  experimental.rs: AsyncFilesystem, TokioAdapter          │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│  Low-Level Protocol Layer (ll/)                          │
│  request.rs: AnyRequest, Operation enum, op structs      │
│  reply.rs: Response trait, ResponseStruct, DirEntList     │
│  argument.rs: zero-copy argument parsing                 │
│  fuse_abi.rs: C ABI struct definitions (zerocopy)        │
│  flags/: bitflags for each operation type                │
│  ioctl.rs: ioctl definitions for /dev/fuse               │
│  notify.rs: kernel notification wire format              │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│  Mount / Transport Layer                                 │
│  mnt/mod.rs: Mount enum dispatch                         │
│  mnt/fuse_pure.rs: pure-Rust mount via fusermount        │
│  mnt/fuse2.rs, fuse3.rs: libfuse FFI wrappers           │
│  channel.rs: read/write to /dev/fuse fd                  │
│  dev_fuse.rs: /dev/fuse file handle                      │
└──────────────────────────────────────────────────────────┘
```

### Layering assessment

The architecture has clear three-tier layering:

1. **High-level API** (`Filesystem` trait, typed replies) — user-facing.
2. **Low-level protocol** (`ll/`) — binary parsing/serialization, ABI structures.
3. **Mount/transport** (`mnt/`, `channel.rs`) — OS-specific mount and I/O.

Layering is clean overall. Main boundary erosion:

- `request.rs` (high-level) directly constructs reply objects with low-level `ReplySender`.
- `session.rs` contains both session lifecycle and the event loop — distinct responsibilities.
- `lib.rs` (1044 lines) hosts the `Filesystem` trait, `FileAttr`, `KernelConfig`, `FileType`, and top-level mount functions.

### Documentation vs. code drift

- README states "The only thing we rely on in the real libfuse are mount and unmount calls" — outdated since pure-Rust mount is now default on Linux.
- `CHANGELOG.md` lists version `0.17 (Unreleased)` with changes, but `Cargo.toml` still shows `0.16.0`. Expected for pre-release.
- The `mount()` function is deprecated but still documented in module-level docstring.

### Long-term drift risks

- `experimental` module's `TokioAdapter` covers only 4 of 40+ `Filesystem` operations. As the main trait evolves, this will fall further behind.
- Multi-threading support (`n_threads`, `clone_fd`) is gated behind runtime checks and Linux-only ifdefs, creating divergent code paths.

---

## B. Design Patterns & Structure

### Patterns currently in use

| Pattern | Where | Assessment |
|---------|-------|------------|
| Newtype wrappers | `INodeNo`, `FileHandle`, `LockOwner`, `RequestId`, `Generation`, `Errno` | Well-applied |
| Type-safe reply objects | `reply.rs` — one struct per operation type | Ensures exactly-once reply via `Drop` |
| Trait-based polymorphism | `Filesystem`, `AsyncFilesystem`, `Response` | Core API design, appropriate |
| Enum dispatch | `MountImpl`, `Operation`, `MountOption` | Appropriate |
| Zero-copy parsing | `zerocopy::FromBytes` in `argument.rs`, `ll/request.rs` | Correct for performance |
| Arc-based shared ownership | `DevFuse` via `Arc`, `FilesystemHolder` via `Arc` | Necessary for multi-thread |
| RAII cleanup | `ReplyRaw::Drop`, `Mount::Drop`, `BackingId::Drop` | Critical for correctness |

### Missing patterns

- No explicit state machine for session lifecycle.
- No builder for `FileAttr` (14 fields, including platform-specific ones).
- No domain-specific error enum for session/mount errors.

### Problematic patterns

- Callback-based reply API couples dispatch with response delivery.
- 13-parameter `setattr` method on `Filesystem`.

---

## C. Correctness & Risk Review

### P0: Critical

- **C-1**: `unwrap()` in `ReplyOpen::open_backing()` / `ReplyCreate::open_backing()` can panic in user code (`reply.rs:335,474`).
- **C-2**: `assert!` in `fuse_pure.rs:400-404` (fd <= 2 check) will panic in production.
- **C-3**: `system_time_from_time` produces incorrect results for pre-epoch times with nonzero nsecs (`time.rs:40-48`, acknowledged by TODO).
- **C-4**: `FUSE_INTERRUPT` not handled — blocking operations cannot be cancelled (`request.rs:117-120`).

### P1: Important

- **C-5**: No backpressure on `tokio::spawn` in `TokioAdapter`.
- **C-6**: `BackingId` silently drops kernel resources if channel dropped first.
- **C-7**: `FuseReadBuf::as_mut` shrinks usable buffer size (unencoded invariant).
- **C-8**: Two distinct unmount code paths.

### Async correctness

- Codebase is primarily synchronous. Event loop uses blocking `read()` — correct.
- `TokioAdapter` calls `writev()` (blocking) inside tokio tasks — acceptable for FUSE.
- No cancellation tokens or shutdown signals in `TokioAdapter`.

### Unsafe usage

All `unsafe` blocks justified. Primary locations: FFI to libfuse, ioctl calls, `from_raw_fd`, `pre_exec` closures, one `transmute` (repr(transparent)).

---

## D. Performance Review (Hypothesis-Driven)

| ID | Hypothesis | Location | Impact |
|----|-----------|----------|--------|
| H-1 | Single-threaded event loop is primary throughput bottleneck | `session.rs` | High for I/O workloads |
| H-2 | 16MB per-thread buffer allocation | `read_buf.rs` | Medium — wasteful for non-write workloads |
| H-3 | `SmallVec` in `ResponseBuf` avoids heap for small replies | `ll/reply.rs` | Well-tuned |
| H-4 | `detect_fusermount_bin()` probes filesystem on every mount | `fuse_pure.rs` | Low — one-time cost |
| H-5 | `Channel::send` uses `writev` — optimal scatter-gather I/O | `channel.rs` | Good |

---

## E. Testing & Coverage

### Unit test inventory

| Module | Tests | Coverage |
|--------|-------|----------|
| `reply.rs` | 14 | Good |
| `ll/reply.rs` | 14 | Good |
| `ll/argument.rs` | 5 | Good |
| `ll/request.rs` | 0 | **Gap** |
| `mnt/mod.rs` | 2 | Moderate |
| `mnt/mount_options.rs` | 3 | Good |
| `time.rs` | 3 | Moderate |
| `session.rs` | 0 | **Gap** |
| `channel.rs` | 0 | **Gap** |
| `notify.rs` | 0 | **Gap** |
| `experimental.rs` | 0 | **Gap** |
| `request.rs` (dispatch) | 0 | **Gap** |

### Missing test coverage

1. ACL enforcement in `dispatch_req`
2. Handshake protocol (version negotiation, error responses)
3. `ReplyRaw::Drop` safety net
4. Notification wire format
5. `FuseReadBuf` alignment

### Property-based testing candidates

- `time_from_system_time` / `system_time_from_time` round-trip
- `DirEntList::push` buffer boundary behavior
- `ArgumentIterator` with random byte slices (fuzzing)
- `MountOption` parsing round-trip

---

## F. Dependency & Security Review

| Dependency | Version | Status | Notes |
|-----------|---------|--------|-------|
| `bitflags` | 2.9 | Active | None |
| `libc` | 0.2.51 | Active | None |
| `log` | 0.4.6 | Active | None |
| `memchr` | 2.7.2 | Active | None |
| `num_enum` | 0.7.5 | Active | None |
| `page_size` | 0.6.0 | Low activity | Replaceable with `libc::sysconf` |
| `parking_lot` | 0.12 | Active | None |
| `ref-cast` | 1.0.25 | Active | None |
| `smallvec` | 1.6.1 | Active | None |
| `zerocopy` | 0.8 | Active | None |
| `nix` | 0.30.0 | Active | Heavy — 9 feature flags |
| `async-trait` | 0.1 | Active | **Unnecessary with MSRV 1.85** |
| `tokio` | 1.48.0 | Active | Optional, appropriate |

---

## G. Feature → Code → Test → Documentation Map

| Feature | Module(s) | Tests | Docs |
|---------|-----------|-------|------|
| Filesystem trait (core) | `lib.rs` | Integration | Good |
| Mount/unmount | `mnt/`, `session.rs` | Unit + integration | Basic |
| Pure-Rust mount | `mnt/fuse_pure.rs` | Integration | **Undocumented** |
| Reply types | `reply.rs`, `ll/reply.rs` | 28 unit tests | Good |
| Request parsing | `ll/request.rs`, `ll/argument.rs` | 5 unit tests | **Weak** |
| Newtype wrappers | `ll/request.rs` | None | Good (docs) |
| Notifications | `notify.rs`, `ll/notify.rs` | **None** | Method-level |
| Passthrough fd | `passthrough.rs` | Shell test | Moderate |
| Async/experimental | `experimental.rs` | **None** | **None** |
| Multi-threading | `session.rs` | **None** | Config field only |
| ACL | `session.rs`, `request.rs` | **None** | Enum docs |
| Serializable | `lib.rs` (serde) | dev-dep only | **Undocumented** |

---

## Prioritized Issue List

### P0 — Critical

| ID | Issue | Location |
|----|-------|----------|
| P0-1 | `system_time_from_time` incorrect for pre-epoch times with nonzero nsecs | `time.rs:40-48` |
| P0-2 | `unwrap()` in `open_backing()` can panic in user code | `reply.rs:335,474` |
| P0-3 | `assert!` in mount path will panic (fd <= 2) | `fuse_pure.rs:400-404` |
| P0-4 | `FUSE_INTERRUPT` not handled | `request.rs:117-120` |

### P1 — Important

| ID | Issue | Location |
|----|-------|----------|
| P1-1 | `TokioAdapter::new()` panics on runtime build failure | `experimental.rs:138` |
| P1-2 | `experimental` module: no docs, no tests, 4/40+ ops | `experimental.rs` |
| P1-3 | No unit tests for ACL, handshake, session, notifications | Multiple |
| P1-4 | `setattr` takes 13 positional parameters | `lib.rs:444-467` |
| P1-5 | Session lifecycle not encoded in types | `session.rs:139` |
| P1-6 | `async-trait` unnecessary with MSRV 1.85 | `Cargo.toml:38` |
| P1-7 | Two distinct unmount code paths | `session.rs` |
| P1-8 | `page_size` crate is low-activity | `Cargo.toml:33` |
| P1-9 | `BackingId` silently drops kernel resources | `passthrough.rs:60-68` |
| P1-10 | `detect_fusermount_bin()` forks 8 processes | `fuse_pure.rs:158-183` |

### P2 — Nice-to-have

| ID | Issue | Location |
|----|-------|----------|
| P2-1 | `lib.rs` hosts too many concerns | `lib.rs` |
| P2-2 | No builder for `FileAttr` | `lib.rs:175-207` |
| P2-3 | `MountOption::CUSTOM` uses SCREAMING_CASE | `mount_options.rs:35` |
| P2-4 | `option_to_string` allocates for static strings | `mount_options.rs:145-166` |
| P2-5 | Duplicate test logic between reply test modules | `reply.rs`, `ll/reply.rs` |
| P2-6 | `FuseReadBuf` alignment compensation at use-site | `read_buf.rs` |
| P2-7 | Stale TODO about `request.rs` going away | `request.rs:6` |
| P2-8 | `Lock` type uses tuple for range | `ll/request.rs:164-166` |
