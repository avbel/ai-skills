---
name: otel-observable-handles-rust
description: Use when registering OpenTelemetry observable instruments (gauge, counter, up-down counter) in Rust with opentelemetry_sdk 0.27-0.33+. Enforces single startup registration, #[must_use] handle retention, and avoiding unbounded callback/aggregator leaks.
---

# OpenTelemetry Rust Observable-Instrument Lifecycle & Leak Prevention

## How `opentelemetry_sdk` 0.27–0.33 handles observables (checked Dec 2026)

In `opentelemetry` / `opentelemetry_sdk` `0.27` through `0.33.1`, calling `.with_callback(...).build()` registers a boxed closure directly inside `PipelineInner::callbacks` and returns a zero-sized `Observable*<T>` marker (`PhantomData<T>`, no `Drop` unregister hook):

1. **No unregister API:** Once registered, a callback and every `Arc`/value it captures live until `SdkMeterProvider` is dropped. Calling `.u64_observable_*().with_callback(...).build()` repeatedly (per request, per tick, inside a loop, or inside another callback) **leaks memory monotonically** (`opentelemetry-rust#2778`) and grows pipeline callback/aggregator state on every call.
2. **Unbounded instrument/attribute cardinality:** Repeatedly building observables with dynamic names or observing unbounded attribute sets grows `Inserter::aggregators` without bound across export cycles (`Pipeline::produce`).
3. **Startup-owned handle discipline:** Older/alternate OTel SDK designs unregister on handle drop, and returning built handles from a `#[must_use]` startup `register()` function makes single-registration-at-startup verifiable at review time and forward-compatible if a future SDK adds drop-based cleanup.

This applies to **all** observable instruments, not just gauges:
- `u64_observable_gauge` / `f64_observable_gauge` / `i64_observable_gauge`
- `u64_observable_counter` / `f64_observable_counter`
- `i64_observable_up_down_counter` / `f64_observable_up_down_counter`

It does **not** apply to synchronous instruments (counter, histogram,
up-down counter) — though those should also be constructed once and cloned/reused rather than rebuilt per request.

## Smell test

If you see fire-and-forget registration or registration inside any repeating code path, fix it:

```rust
// SMELL / LEAK RISK:
// 1. If called more than once (per request, per task, per reconnect), each
//    `.with_callback(...).build()` permanently appends another boxed closure
//    to PipelineInner::callbacks until SdkMeterProvider drops.
// 2. Ignoring the return value hides registration lifetime in code review and
//    breaks if an SDK version unregisters on handle drop.
meter
    .u64_observable_gauge("my.metric")
    .with_callback(move |obs| obs.observe(value(), &[]))
    .build();
```

The compiler does not warn. Mark your startup registration function `#[must_use]` (see below) and audit call sites in code review.

## The pattern

Centralize all observable registrations into startup `register()` functions that return `Vec<Box<dyn std::any::Any>>`, bind them in `main()` for the entire process lifetime, and drop them only after `provider.shutdown()`:

```rust
/// Register observable instruments once at startup.
///
/// Call only once per process; repeating `.with_callback(...).build()` leaks
/// callbacks in `PipelineInner::callbacks`. Keep the returned handles alive
/// until after `SdkMeterProvider::shutdown()`.
#[must_use]
pub fn register(meter: &Meter, state: Arc<AppState>) -> Vec<Box<dyn std::any::Any>> {
    let mut handles: Vec<Box<dyn std::any::Any>> = Vec::new();

    handles.push(Box::new(
        meter
            .u64_observable_gauge("rpc_node.status")
            .with_description("Operational status (0=unavailable, 1=degraded, 2=ok)")
            .with_callback({
                let state = state.clone();
                move |obs| obs.observe(state.status_code(), &[])
            })
            .build(),
    ));

    handles.push(Box::new(
        meter
            .u64_observable_gauge("rpc_node.epoch")
            .with_description("Current chain epoch")
            .with_callback({
                let state = state.clone();
                move |obs| obs.observe(state.epoch(), &[])
            })
            .build(),
    ));

    handles
}
```

In `main()`:

```rust
let telemetry = init_telemetry(&config)?;

// Bind for process lifetime. Underscore prefix prevents unused-variable
// warnings; the `_` is NOT `_` (which would drop immediately).
let _gauge_handles = telemetry::observer::register(&telemetry.metrics.meter, state.clone());

// ... run app ...

telemetry.shutdown(Duration::from_secs(5)).await;
// `_gauge_handles` drops here, AFTER provider shutdown — safe, no
// produce() cycle can fire against unregistered instruments.
drop(_gauge_handles);
```

## Critical details

1. **Bind to `_name`, not `_`.** `let _ = register(...)` drops immediately
   and reproduces the bug. Use `_gauge_handles` (any leading-underscore
   identifier).

2. **Drop AFTER `provider.shutdown()`**, not before. The shutdown call
   flushes a final export cycle; keeping handles alive across shutdown keeps
   ownership explicit and safe across SDK versions.

3. **Mark `register()` `#[must_use]` and call it once.** Never invoke
   `.u64_observable_*().with_callback(...).build()` inside loops, reconnect
   handlers, or request paths — register once at startup and read shared
   atomic/lock-free state (`Arc<AppState>`) inside the callback.

4. **Use `Vec<Box<dyn Any>>`, not a struct.** The handle types from
   `opentelemetry-sdk` are not part of the public API and change between
   versions; `dyn Any` decouples the registration site from version churn.
   You never call methods on the handles — only `Drop` matters.

5. **One vec per `register()` function is fine.** No need to thread it
   through multiple modules. If you have several observer modules
   (`observer::register`, `mem_observer::register_proc_gauges`, etc.),
   each returns its own `Vec` and `main` binds each to its own
   `_handles_<name>` variable.

## Verification

On a service exporting every 30s, repeated observable registration or unbounded
attribute cardinality shows up as steady net-retained heap growth across
multi-hour runs (attributed to callback registration or `Pipeline::produce` /
`Inserter::cached_aggregator`).

Diagnose with `jeprof --base=first.heap last.heap` (differential mode,
not hotspot mode). Hotspot mode shows what allocates *most*; differential
shows what is allocated and *never freed* — that's the leak signal.

With single startup registration and bounded attributes, retained heap bytes
attributable to the OTel metrics pipeline stay flat across multi-hour soak runs.

## Why differential heap profiling matters here

Pipeline growth is invisible in short hotspot profiles because each export or
repeated registration allocates a small amount. Cumulative growth only stands
out when you compare two heap snapshots taken hours apart. If you only ever
profile hotspots, you will chase larger but bounded allocators (request
handlers, caches) and miss unbounded retention.

## Quick checklist when reviewing OTel code

- [ ] Every `.observable_*().with_callback(...).build()` runs **once at startup**, never in loops, request paths, reconnect handlers, or other callbacks.
- [ ] Every `.observable_*().build()` call site captures the return value.
- [ ] Capture target is a `Vec<Box<dyn Any>>` (or equivalent long-lived
      collection), not `let _ = ...`.
- [ ] Registration function returns the vec and is marked `#[must_use]`.
- [ ] In `main`, the bound name has a leading underscore but is **not**
      a bare `_` (which is a discard pattern, not a binding).
- [ ] The handles vec is dropped *after* `telemetry.shutdown()` returns.
- [ ] Callback attributes are low-cardinality and bounded (no unbounded IDs or timestamps).
