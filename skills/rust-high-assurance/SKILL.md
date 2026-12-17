---
name: rust-high-assurance
description: Build justifiably-trustworthy Rust — threat modeling, what memory safety does and does NOT prevent, disciplined unsafe, robustness (fallible APIs, try_reserve, no-panic), no_std portability, supply-chain hardening (cargo-audit, lockfiles, pinned toolchains), fuzzing, and formal methods. Use when security, assurance, or safety-critical robustness matter — not just "does it compile".
---

# High Assurance Rust

Practices from *High Assurance Rust* (Tiemoko Ballo) for software you can **justifiably trust** — enough evidence to back confidence in functionality *and* security. Goal: minimize vulnerabilities and make attacks impractical, not "impossible". Complements `rust-conventions`, `dev-testing`, `power-rust`; this skill is about the *assurance* layer above "it compiles".

## Core framing

- **Bug vs. vulnerability** — a vulnerability is a bug an attacker can exploit. "Can't log in with valid creds" is a bug; "can log in with *invalid* creds" is a vulnerability. Assurance targets both robustness (no bugs) and security (no exploitable bugs).
- **Assurance = level of confidence**, built by layering tools/processes. Three categories, applied together:
  - **Static** — checks on code *without running it* (compiler, types, lints, model checking).
  - **Dynamic** — checks by *running* it (tests, fuzzing, sanitizers, benchmarks).
  - **Operational** — measures while it runs in *production* (hardening, isolation, monitoring).
- **No single tool finds all bugs.** Map work onto the static/dynamic × known/unknown quadrant: signature scanners (e.g. `cargo-audit`) catch *known* bugs; fuzzing/verification probe *unknown* ones. Verification can prove the *absence of a class* of bugs (no false negatives for that class) but the class is limited. Combine techniques; assume residual risk.
- **Lean lightweight.** Prefer fast, repeatable techniques that ship quality code faster over heavyweight process. Bias toward development speed, escalate rigor where the threat justifies it.

## Threat modeling (do this first, shift-left)

Cheapest to fix issues before code exists. Workflow:
1. **Identify assets** — data/resources worth protecting.
2. **Enumerate threats** per asset's attack surface — start from sources of *untrusted input*.
3. **Rank** — `risk = likelihood × severity`.
4. **Mitigate** — controls proportional to ranked risk.
5. **Test** the mitigations' efficacy.

Use **STRIDE** as the threat taxonomy: **S**poofing (auth), **T**ampering (integrity), **R**epudiation (non-repudiation), **I**nformation disclosure (confidentiality), **D**enial of service (availability), **E**levation of privilege (authorization). Drive every security decision from the realities of the *production* environment (cloud, client device, embedded ECU…).

## What Rust's safety does — and doesn't — give you

Rust's compiler **proves the absence of memory-corruption bugs** (use-after-free, buffer overflow, data races) for safe code, at bare-metal speed. Know the boundaries:

- **Spatial safety** (in-bounds access), **temporal safety** (no use-after-free/double-free), and **type safety** are enforced for safe code — the exploitation primitives that break "code-data isolation" (the *weird machine* model) are removed.
- Rust does **not** prevent: logic bugs, auth/authorization flaws, integer-overflow *semantics* (wraps in release unless you opt into checks/`checked_*`), resource exhaustion/DoS, supply-chain compromise, side channels, or unsoundness introduced via `unsafe`/FFI.
- So safe Rust shrinks the memory-safety attack surface dramatically — then threat-model and test the *rest*.

## Disciplined `unsafe`

- Default to **`#![forbid(unsafe_code)]`** at the crate root. It turns any `unsafe` into a compile error; building a third-party `#![forbid(unsafe_code)]` dependency from source lets the compiler *verify* the claim.
- When `unsafe` is unavoidable, **encapsulate it in a small, sound safe abstraction** that upholds every invariant the compiler can no longer check. Each `unsafe` block gets a `// SAFETY:` comment stating the invariant relied on (see `power-rust`).
- **Unsafety ≠ unsoundness:** `unsafe` is fine if the surrounding safe API can never trigger UB for *any* input. Unsoundness = a safe caller can cause UB. Audit `unsafe` for soundness, keep it minimal and isolated in dedicated modules; model-check it where stakes are high.
- **Recent soundness pitfalls (1.99–1.100)**: never un-leak a `Box::leak` reference (use `Box::into_raw`/`Box::into_non_null`); use `size_of_val_raw`/`Layout::for_value_raw` instead of fake references; never match a union field and its tag in a single pattern (split the match); `#[unsafe(no_mangle)]` on generic items is a hard error; `volatile` accesses to non-abstract-machine memory may trap.

## Robustness & high availability

For software that "must survive" (no patches, no failures):

- **Fallible APIs** — return `Result` instead of panicking on recoverable conditions; reserve `panic!` for truly unreachable contract violations. Prefer `TryFrom`/`TryInto` for fallible conversions, `From`/`Into` for infallible. On Rust 1.100+, express statically unreachable errors as `Result<T, !>` and use `std::mem::DropGuard` (`DropGuard::dismiss` on commit) for panic-safe rollback of security-critical state.
- **Handle OOM** — in memory-constrained / long-running systems use **fallible allocation**: `Vec::try_reserve`/`try_reserve_exact` and `HashMap::try_reserve` (stable) surface allocation failure as `Result` instead of aborting; custom allocators for `Vec`/`Box` are stable since 1.100, but the fallible-constructor part (`Box::try_new_in` etc.) is still unstable. Prefer pre-sized + `try_reserve` over infallible `push`/`extend` in hot allocation paths.
- **No-panic posture** — audit for hidden panics (indexing, `unwrap`, integer division, slicing); prefer `get()`, `checked_*`, explicit bounds. Validate all untrusted input at the boundary, fail fast with a typed error.
- **Catch integer overflow in release** — overflow panics in debug but silently wraps in release by default. For high-assurance builds set `overflow-checks = true` under `[profile.release]` (small runtime cost) and/or use `checked_*`/`saturating_*`/`Wrapping` explicitly where wrapping is intended.
- **Encode invariants in types** — newtypes with validating constructors, `NonZero*`, typestate — so invalid states are unrepresentable rather than runtime-checked (see `design-patterns-rust`).

## Portability (no_std, embedded, freestanding)

- **`#![no_std]`** drops the standard library so code runs on bare metal / any OS; use `core` + (optionally) `alloc`. Pair with `heapless` for fixed-capacity, allocation-free collections when there's no allocator.
- **Freestanding / hardened binary** — for hardened deployment, strip the runtime, **strip debug symbols** (`strip = "symbols"` / `cargo-binutils`), and minimize the trusted surface. Rust enables `static-pie` on GNU targets (1.99+) and all Musl targets (1.102+).
- **CFFI** — expose a hardened Rust component to other languages via `extern "C"` + `#[unsafe(no_mangle)]` (Edition 2024; `unsafe extern "C"` for imports). The FFI boundary is `unsafe` by nature — validate at the edge and keep the unsafe surface tiny.

## Supply-chain hardening

- **`cargo-audit`** — scan the whole dependency graph (direct + transitive) against the **RustSec Advisory Database** for known-vulnerable / unmaintained crates. Run in CI; fail on advisories.
- **Reproducible builds** — commit **`Cargo.lock`** for anything that builds an executable so everyone builds identical dependency versions; add **`rust-toolchain.toml`** to pin the compiler version and target. `cargo update` deliberately, then `cargo test`.
- **Pin/self-host critical deps** — git dependencies can lock to a `rev` (commit hash) and live in a private/self-hosted repo: `clap = { git = "…", rev = "31bd0b5" }`. Keep a known-good internal version while you vet upstream.
- **Minimize and vet** the dependency graph — fewer, well-trusted deps; enable `[lints.cargo] unused_dependencies = "warn"` (1.100+) to prune unused crates; ban duplicate versions of security-critical crates (e.g. allowlist crypto publishers). Consider `cargo-vet`/`cargo-deny` to enforce policy, and prefer crates.io Trusted Publishing (`trustpub_only`) for your own releases.
- **Patch Cargo/rustc promptly & lock installs** — keep toolchains updated for Cargo/stdlib security advisories (e.g. 2026 Cargo CVEs `CVE-2026-33056`, `CVE-2026-5222`, `CVE-2026-5223`, and point releases like `1.100.1`). `cargo install` uses the `.crate` tarball's lockfile by default since 1.100; still pin explicit versions (`cargo install foo@1.2.3`).
- **Dependency cooldowns** (Rust 1.100+, built into Cargo) — set `[registry] global-min-publish-age = "3 days"` in `.cargo/config.toml` so the resolver skips freshly published versions; malicious releases (such as targeted crate takeovers) are *often* caught within hours or days of publication. Complements `cargo-audit`, does not replace review. Details: `rust-1-100` skill, Cargo section.
- **CI cache hygiene** — never expose secrets as environment variables to CI jobs that write public caches (`target/`). In Sep 2026, `cargo miri` leaked env vars into cached `target/` directories on GitHub Actions (fixed in `nightly-2026-09-22`, but build scripts can still leak env vars). Audit GitHub Actions workflows with `zizmor`.

## Recommended toolchain

| Tool | Role |
|------|------|
| `rustc` + types | the primary static prover — make the compiler do the work |
| **clippy** | 500+ lints. The default `clippy::all` group bundles `correctness` (**deny**) + `suspicious`/`style`/`complexity`/`perf` (warn). The high-assurance opt-in groups are `clippy::pedantic`, `clippy::nursery`, and `clippy::cargo` (all allow-by-default). Run `cargo clippy` in CI with `-D warnings`. |
| **rustfmt** | consistent formatting → smaller diffs, easier review |
| **rustdoc** | `///` docs render to a site **and run as tests** (`cargo test --doc`) — keeps examples correct. Use `//!` for crate docs. |
| `cargo-modules` | text render of module architecture for review |
| `cargo-audit` | dependency vulnerability scan (above) |
| `cargo-binutils` | inspect/strip binaries (`size`, `nm`, `objdump`, `strip`) |

## Dynamic assurance — testing & fuzzing

- **Unit + integration + doc tests** are the baseline; fallible and incomplete but high-value (see `dev-testing`). Test with officially-released **test vectors** where they exist (e.g. crypto).
- **Property-based testing** (`proptest`/`quickcheck`) — assert invariants over generated inputs, not hand-picked cases.
- **Differential fuzzing** — run your implementation and a trusted reference (e.g. std collection) on the same fuzzer-generated inputs and assert identical behavior; surfaces divergences pure unit tests miss. Use `cargo-fuzz` (libFuzzer) or `afl.rs`.
- **Sanitizers / `Miri`** — run tests under `Miri` (pin nightly ≥ `2026-09-22` and keep secrets out of cached CI jobs) to catch UB in `unsafe` Rust. Note `Miri` **cannot execute FFI / `extern` calls** — for FFI-heavy code pivot to `cargo-careful` or build with ASan/TSan (`-Zsanitizer`, nightly).
- **Lesson:** dynamic testing can *miss* intentional backdoors (the book demos an RC4 backdoor passing tests). Dynamic ≠ sufficient — pair it with manual static review and verification for trust-critical code.

## Formal methods (escalate for trust-critical code)

- **Model checking** — `kani` (bounded model checker) exhaustively verifies harnessed properties over all inputs within bounds, including `unsafe` code. Good cost/rigor trade-off for critical functions.
- **Deductive verification / refinement types** — heavier tools that prove functional-correctness contracts: `creusot` and `verus` for functional correctness, `flux` for refinement types. (Prefer these over the largely-unmaintained `prusti`.) Reserve for the highest-assurance kernels.
- Treat these as the top of the rigor ladder: most value comes from compiler + lints + tests + fuzzing; reach for proofs where a defect is unacceptable. For regulated safety-critical environments (automotive/aerospace/medical), evaluate qualified toolchains aligned with the Ferrocene Language Specification (FLS), adopted by the Rust Project.

## Quick checklist

- [ ] Threat model written; assets, untrusted inputs, STRIDE threats ranked by `likelihood × severity`
- [ ] `#![forbid(unsafe_code)]` (or every `unsafe` isolated, `// SAFETY:`-documented, sound, Miri-checked)
- [ ] `cargo clippy -D warnings`, `cargo fmt --check`, `cargo test` (incl. `--doc`) green in CI
- [ ] `cargo-audit` clean; `Cargo.lock` + `rust-toolchain.toml` committed; deps minimized/pinned
- [ ] Boundaries validated; fallible APIs (`Result`/`try_reserve`) over panics; invariants encoded in types
- [ ] Fuzz/property tests for parsers & untrusted-input paths; model-check trust-critical functions

## Cross-references

- Testing workflow → `dev-testing` · General style → `rust-conventions` · LLM-bug reduction → `power-rust`
- Types/invariants → `design-patterns-rust` · Errors → `anyhow-rust`, `eyre-rust` · Binary hardening/size → `rust-high-performance`
