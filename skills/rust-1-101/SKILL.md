---
name: rust-1-101
description: Rust 1.101.0 (2026-12-24) new features — std::sync::SyncView, #[inline] on async fn poll, {Rc,Arc}::is_unique, slice::split_once/rsplit_once, const funnel shifts, RawWakerVTable alignment, and windows-gnu native TLS. Use when upgrading to Rust 1.101, wrapping !Sync fields in SyncView, inlining async fn polls, or checking Rc/Arc uniqueness.
---

# Rust 1.101 — New Features

Rust 1.101.0 ships on **2026-12-24** (branched from master 2026-11-06; verified against final beta on 2026-12-17). Use this skill when a project targets Rust ≥ 1.101 or uses its new APIs. For the previous release see [`rust-1-100`](../rust-1-100/SKILL.md) (never type, `Allocator`, `DropGuard`, Cargo cooldowns). For compatibility and platform details see [references/compatibility.md](references/compatibility.md).

- Detailed changelog: <https://releases.rs/docs/1.101.0/>
- Performance-relevant fallout of this release: see `rust-high-performance`'s [new-rust-features reference](../rust-high-performance/references/new-rust-features.md).

## `std::sync::SyncView<T>` — Zero-Cost `Sync` for Exclusive-Access Fields

`SyncView<T>` (also in `core::sync::SyncView`) unconditionally implements `Sync` even when `T: !Sync`. It permits exclusive (`&mut`) access to any `T`, and permits shared (`&`) access **only** when `T: Sync`. Because a `&SyncView<T>` exposes no API at all for non-`Sync` `T`, sharing `&SyncView<T>` across threads is always sound — a compile-time mutex with zero runtime cost.

```rust
use std::sync::SyncView;
use std::sync::mpsc::{self, Receiver};
use std::thread;

struct Inbox {
    name: &'static str,
    // `Receiver<u32>` is `Send` but `!Sync`; wrapping it keeps `Inbox: Sync`.
    receiver: SyncView<Receiver<u32>>,
}

impl Inbox {
    fn name(&self) -> &'static str {
        self.name
    }

    fn recv(&mut self) -> u32 {
        self.receiver.as_mut().recv().unwrap()
    }
}

fn demo() {
    let (tx, rx) = mpsc::channel();
    let mut inbox = Inbox { name: "jobs", receiver: SyncView::new(rx) };
    tx.send(42).unwrap();

    // Share `&Inbox` across threads even though `Receiver` is `!Sync`:
    thread::scope(|s| {
        let h = s.spawn(|| inbox.name());
        assert_eq!(h.join().unwrap(), "jobs");
    });

    // Exclusive `&mut` access still works without locking:
    assert_eq!(inbox.recv(), 42);
}
```

Key methods & rules:

- `#[repr(transparent)]` zero-cost wrapper.
- Constructors, conversions, and pinned accessors (all `const fn`): `SyncView::new(t)`, `SyncView::into_inner(self)`, `SyncView::from_mut(&mut T)`, `SyncView::from_pin_mut(Pin<&mut T>)`, `as_pin_mut(Pin<&mut Self>)`, and `as_pin_ref(Pin<&Self>)` (requires `T: Sync`).
- Trait forwarding: `AsMut<T>` works for any `T: ?Sized`; `AsRef<T>` requires `T: Sync`. `SyncView` also forwards `Future`, `FnOnce`/`FnMut`, and `AsyncFnOnce`/`AsyncFnMut`, so a `SyncView<Fut>` can be `.await`ed directly.
- **Structural pinning**: `SyncView<T>` structurally pins `T` (so it works seamlessly around `Future`s that are `Send` but `!Sync`).
- **When to use**: when a struct contains a `Send + !Sync` field (e.g. `mpsc::Receiver`, a `Future`, a `Cell`-bearing helper) that callers only ever mutate via `&mut self`, and you previously had to wrap it in a dummy `Mutex` solely to make the outer struct `Sync`. Do not use it if shared `&self` methods actually need to read the inner `!Sync` field — that still requires a synchronization primitive.

## `#[inline]` Moves to the Generated `poll` of `async fn`

Previously, `#[inline]` / `#[inline(always)]` / `#[inline(never)]` on an `async fn` only controlled the outer wrapper function that constructs the future, not the compiler-generated `Future::poll` state machine. Since 1.101 (PR #149245), inline attributes on an `async fn` (and `async ||` closures) are **moved** to the generated `poll` body — the outer future-constructing function uses normal compiler heuristics. (Only `#[cold]` applies to both the outer function and `poll`.)

```rust
#[inline]
pub async fn fast_path(rx: &mut tokio::sync::mpsc::Receiver<u64>) -> Option<u64> {
    rx.recv().await
}
```

Guidance:

- Useful for small, hot `pub async fn` library helpers called across crate boundaries where `poll` previously showed up as an out-of-line call.
- Measure before annotating: forcing `#[inline(always)]` on large `async fn` state machines increases binary size, compile time, i-cache pressure, and `poll` stack frames.

## `{Rc, Arc}::is_unique`

Checks whether there are no other strong or `Weak` pointers to the allocation:

```rust
use std::sync::Arc;

let arc = Arc::new(5);
let ptr: *const i32 = Arc::as_ptr(&arc);

// Unlike `Arc::get_mut(&mut arc).is_some()`, `is_unique` does NOT create a
// `&mut T`, so existing raw pointers into the allocation stay valid.
assert!(Arc::is_unique(&arc));
assert_eq!(unsafe { *ptr }, 5);
```

Signature: `pub fn is_unique(this: &Self) -> bool` on both `Rc<T, A>` and `Arc<T, A>` (`T: ?Sized, A: Allocator`).

Rules and caveats:

- Always returns the same boolean as `get_mut(this).is_some()`, and `Arc::is_unique` properly synchronizes with concurrent drops of other `Arc` handles.
- Unlike `get_mut`, it takes `&Self` and creates no `&mut T`, so it neither requires mutable access nor invalidates raw pointers derived from `as_ptr`.
- **TOCTOU caveat**: if another thread can call `clone` or `downgrade` through a shared `&Arc` between `Arc::is_unique(&arc)` and `Arc::get_mut_unchecked(&mut arc)`, the result can become stale. Ensure exclusive access to the `Arc` before relying on uniqueness for `unsafe` mutation.

## `<[T]>::split_once` and `<[T]>::rsplit_once`

Predicate-based single split on arbitrary slices, mirroring `str::split_once` / `str::rsplit_once`:

```rust
let line = b"content-type: application/json";
let (key, val) = line.split_once(|&b| b == b':').unwrap();
assert_eq!(key, b"content-type");
assert_eq!(val, b" application/json");

let path = b"a/b/c.rs";
let (dir, file) = path.rsplit_once(|&b| b == b'/').unwrap();
assert_eq!(dir, b"a/b");
assert_eq!(file, b"c.rs");
```

Signatures:
- `pub fn split_once<F>(&self, pred: F) -> Option<(&[T], &[T])> where F: FnMut(&T) -> bool`
- `pub fn rsplit_once<F>(&self, pred: F) -> Option<(&[T], &[T])> where F: FnMut(&T) -> bool`

The matched element itself is excluded from both returned subslices. Prefer these over `iter().position(...)` + manual slice indexing when parsing `&[u8]` protocols or token slices.

## Const Funnel Shifts on Unsigned Integers

Double-width bit shifts are now stable (and `const fn`) on `{u8, u16, u32, u64, u128, usize}`:

```rust
// Concatenate (self << BITS) | right, shift left by `n`, and take the high bits:
const HI: u32 = 0x1234_5678u32.funnel_shl(0x9ABC_DEF0, 8);
assert_eq!(HI, 0x3456_789A);

// Shift right by `n` and take the low bits:
const LO: u32 = 0x1234_5678u32.funnel_shr(0x9ABC_DEF0, 8);
assert_eq!(LO, 0x789A_BCDE);
```

Stabilized methods (all `const fn`):
- `funnel_shl(self, right: Self, n: u32) -> Self`
- `funnel_shr(self, right: Self, n: u32) -> Self`
- `unsafe fn unchecked_funnel_shl(self, right: Self, n: u32) -> Self`
- `unsafe fn unchecked_funnel_shr(self, right: Self, n: u32) -> Self`

Caveats:
- Unlike `rotate_left` / `rotate_right` (which unconditionally reduce `n` modulo `Self::BITS`), `funnel_shl` / `funnel_shr` inherit overflow checks like `<<`/`>>`: they panic when `n >= Self::BITS` if overflow checks are enabled, and wrap `n % Self::BITS` when disabled.
- `unchecked_funnel_{shl,shr}` are **immediate UB** if `n >= Self::BITS` — prove the bound in a `// SAFETY:` comment.
- `wrapping_funnel_{shl,shr}` are not yet implemented.

## Other Notable Changes

- **`RawWakerVTable` 8-byte alignment guarantee** (PR #158186): `std::task::RawWakerVTable` is now guaranteed to be at least 8-byte aligned, letting custom async executors safely pointer-tag the low 3 bits of `*const RawWakerVTable`.
- **`windows-gnu` native TLS** (PR #159021): MinGW Windows targets now use native TLS instead of emulated TLS.
- **`#![no_implicit_prelude]` preserves tool attributes** (PR #165377): attributes like `#[rustfmt::skip]` and `#[clippy::...]` now resolve even under `#![no_implicit_prelude]`.
- **Toolchain / targets**: minimum external LLVM raised to **22**; `x86_64-unknown-uefi` and `aarch64-unknown-uefi` lower through LLVM's `*-unknown-uefi` triple on LLVM 24+; Tier 3 target CPUs and features must be supported by the upstream backend; linker retries without `--no-rosegment` when unsupported.

## MSRV Notes

Code using the APIs or `async fn` `#[inline]` semantics in this skill requires `rust-version = "1.101"`. See [references/compatibility.md](references/compatibility.md) before upgrading a workspace or custom toolchain.
