# Rust 1.101 Compatibility Notes

Checklist of changes in Rust 1.101.0 (shipping 2026-12-24; verified against final beta on 2026-12-17) that can affect builds, targets, or custom toolchains. Source: <https://releases.rs/docs/1.101.0/> and linked rust-lang/rust PRs.

## Language & Compiler

- **`#[inline]` on `async fn` moves to generated `poll`** (PR #149245) — inline attributes on `async fn` (and `async ||`) now apply to `Future::poll` rather than the future-constructing wrapper (only `#[cold]` applies to both). Existing `#[inline(always)]` annotations on large `async fn`s may increase binary size, compile time, i-cache pressure, and `poll` stack frames; re-check release code size if you annotated async functions heavily.
- **`#![no_implicit_prelude]` no longer suppresses tool attributes** (PR #165377) — `#[rustfmt::skip]`, `#[clippy::...]`, etc. now work without error in `#![no_implicit_prelude]` modules.
- **Linker fallback for `--no-rosegment`** (PR #166973) — rustc retries linking without `--no-rosegment` if the linker does not support it (helps older or non-GNU linkers).

## Libraries

- **`RawWakerVTable` alignment** (PR #158186) — alignment is now guaranteed to be at least 8 bytes (up from pointer alignment on 32-bit targets). Code asserting exact `align_of::<RawWakerVTable>() == size_of::<usize>()` on 32-bit platforms may need adjustment.

## Platform, Targets & Toolchains

- **Minimum external LLVM bumped to 22** (PR #163572) — distros and custom rustc builds using `--llvm-root` / system LLVM must provide LLVM ≥ 22.
- **`windows-gnu` native TLS** (PR #159021) — `*-pc-windows-gnu` targets switch from emulated TLS to native Windows TLS. Older MinGW toolchains below Rust 1.98's minimums (GNU Binutils 2.44, GCC 14.2, mingw-w64 12.0.0) may fail to link native Windows TLS; also check mixed C/C++ object linking if your C toolchain still emits emutls symbols.
- **UEFI target lowering** (PR #164716) — `x86_64-unknown-uefi` and `aarch64-unknown-uefi` lower through LLVM's `*-unknown-uefi` targets instead of Windows targets when built with LLVM 24 or later.
- **Tier 3 target policy** (PR #162840 / #164682) — Tier 3 targets must only reference target CPUs and features supported by the upstream codegen backend.
