---
name: rust-wasm-conventions
description: Rust WebAssembly conventions for wasm-bindgen, wasm-pack, wasm32-unknown-unknown and WASI 0.2/0.3 targets, JS interop, memory safety, linking changes (1.96+), debugging, tests, performance, binary size, and panic strategy. Use only when a Rust project uses wasm-bindgen, wasm-pack, or targets WebAssembly.
---

# Rust WebAssembly Conventions

Apply these conventions when a Rust project targets WebAssembly (`wasm32-unknown-unknown` for browser/JS via `wasm-bindgen`, or `wasm32-wasip2` / `wasm32-wasip3` for WASI / Component Model). These rules are written for any coding agent, including Claude Code, Codex, Cursor, and Copilot.

## Target Choice & Project Setup

- **Browser / JS interop (`wasm32-unknown-unknown`)**:
  - Set `crate-type = ["cdylib", "rlib"]` (keep `rlib` if native tests or downstream crates depend on it).
  - Use `wasm-bindgen` (`0.2.131+`, MSRV 1.81 lib / 1.88 CLI; moved under `github.com/wasm-bindgen`) as the bridge between Rust and JS/TS.
  - Build and package with `wasm-pack` (`0.15+`, `wasm-pack build`), or invoke `cargo build --target wasm32-unknown-unknown` + `wasm-bindgen-cli` (installable via `cargo binstall wasm-bindgen-cli`), `trunk`, or Vite WASM plugins directly.
- **Server / CLI / sandboxed plugins (WASI & Component Model)**:
  - Target `wasm32-wasip2` (Tier 2) or `wasm32-wasip3` (Tier 2 since Rust 1.100, WASI SDK 34) with WIT interfaces (`wit-bindgen`, `cargo-component`) and a host like `wasmtime` 51+, rather than `wasm-bindgen`.
- **Rust 1.96+ `wasm-ld` undefined-symbol change**: rustc no longer passes `--allow-undefined` to `wasm-ld`. Any raw `unsafe extern "C"` host import (outside `#[wasm_bindgen]`) must carry `#[link(wasm_import_module = "env")]` (or the target module name) or linking will fail.
- **Default Wasm target features (Rust 1.82+) & C ABI (1.86+)**: rustc enables `multivalue`, `reference-types`, `mutable-globals`, `sign-ext`, and `nontrapping-fptoint` by default. Ensure `wasm-opt` / Binaryen is recent enough to support these features (or pass matching `--enable-*` flags).
- **std crate porting gotchas**: for randomness in browser builds configure `getrandom` with its `wasm_js` backend; for `Instant`/`SystemTime` use `web-time`.

## `#[wasm_bindgen]`

- Annotate exported `pub struct`, `pub enum`, and `impl` blocks with `#[wasm_bindgen]`.
- Use `#[repr(u8)]` on enums exposed to JavaScript when compact single-byte representation is useful.
- Expose constructors as `pub fn new() -> Self` inside a `#[wasm_bindgen]` impl block.
- Keep functions intended only for Rust-side tests in impl blocks without `#[wasm_bindgen]`.

## JavaScript Interop and Memory

- Minimize copying across the wasm/JavaScript boundary.
- Keep large data structures in wasm linear memory and expose pointers/slices for JavaScript to read when appropriate. **Memory-growth hazard**: typed-array views created over linear memory (`js_sys::Uint8Array::view`, `wasm_bindgen::memory()`) are **immediately detached/invalidated** if any Rust allocation grows linear memory — copy or re-create the view after any call that may allocate.
- Prefer small copyable return values such as `u32`, `f64`, and `bool` over `String` or complex objects in hot paths.
- For structured JS objects, use `serde-wasm-bindgen` (and `tsify` for generated TypeScript types) instead of the removed `JsValue::from_serde`.
- Import JavaScript functions with `#[wasm_bindgen] extern "C"` blocks (note Edition 2024 requires `unsafe extern "C"` on raw non-`wasm_bindgen` extern blocks).
- Import `memory` from the generated `_bg` module for direct memory access when needed.

## Debugging

- Initialize `console_error_panic_hook` early for readable panic messages in browser consoles.
- Use a `log!` macro wrapping `web_sys::console::log_1` for `println!`-style browser debugging.
- Enable the `console` feature on `web-sys` when using console APIs.
- Use browser `debugger;` statements in JavaScript render loops when stepping through state changes.

## Testing

- Run wasm tests with `wasm-pack test --chrome --headless`, `--node`, or `wasm-bindgen-test` directly via Cargo runner.
- Use `#[wasm_bindgen_test]` instead of `#[test]` for wasm-targeted tests.
- Structure tests with helper builders for known input states and expected output states.

## Performance

- Profile before optimizing; bottlenecks are often in JavaScript interop rather than Rust logic.
- Batch expensive JavaScript API calls.
- Avoid division and modulo in hot loops when simpler branch or bitwise alternatives are clearer and measured faster.
- Wrap `console.time` and `console.timeEnd` in an RAII helper for scope-based profiling when useful.
- Use native benchmarks for wasm-targeted core logic when possible.

## Binary Size

- In release profiles, use `lto = true`, `codegen-units = 1`, `opt-level = "s"` (or `"z"`), and `strip = "symbols"`.
- Post-process with a current Binaryen `wasm-opt -Os` (or `-Oz`) matching rustc's enabled Wasm target features.
- Use `twiggy` (`0.8+`) to inspect which functions dominate binary size. Do **not** rely on `wasm-snip` (unmaintained since 2019 and incompatible with modern Wasm features).
- Avoid `format!`, `to_string`, and string formatting in release hot paths.
- Consider a smaller allocator (`talc`, `lol_alloc`) only when binary size is a proven priority.

## Panics

- On `wasm32-unknown-unknown`, `panic = "abort"` is **already the default** (Wasm exception-handling unwinding is opt-in). To shrink panic formatting code further in size-critical builds, avoid panic-message formatting or use nightly `-Z build-std=std,panic_abort -Z build-std-features=panic_immediate_abort`.
- Replace `unwrap()` and `expect()` with explicit `Result` / `JsError` handling in production wasm paths so JS callers receive catchable exceptions instead of unrecoverable Wasm traps.

