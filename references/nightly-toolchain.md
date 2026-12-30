# Nightly Toolchain Guide

Use this reference for ports that build with the nightly compiler. This branch of the skill assumes nightly is the project's main toolchain.

Commands were last checked on `x86_64-unknown-linux-gnu` with `nightly-2026-12-30` (rustc 1.103.0-nightly) and clang 18. Unstable flags and features change without notice, so recheck them when the pin moves.

## Pin a Dated Nightly

Never depend on the floating `nightly` channel. Commit this `rust-toolchain.toml`:

```toml
[toolchain]
channel = "nightly-2026-12-30"
profile = "minimal"
components = ["clippy", "rustfmt", "miri", "rust-src"]
```

1. `rust-src` is required by `-Zbuild-std`; `miri` is missing from some nightlies, so confirm the date you choose has it.
2. Move the pin in its own PR, on a schedule, with the full parity and benchmark gates.
3. Record baseline benchmarks again after each move. Codegen can change between nightlies.

With Corrosion, set the toolchain before `FetchContent_MakeAvailable(Corrosion)`:

```cmake
set(Rust_TOOLCHAIN "nightly-2026-12-30" CACHE STRING "Rust toolchain used by Corrosion")
```

## Feature Gate Policy

1. Prefer the stable equivalent whenever it is good enough.
2. Allow a `#![feature(...)]` only with a written reason, its tracking issue, and a fallback for returning to stable.
3. Keep gates in as few crates as possible, and out of public API signatures.
4. Do not use features marked incomplete in production code.
5. Do not set `RUSTC_BOOTSTRAP=1` to unlock features on a stable compiler.

| Feature | C++ construct it helps port | Stable fallback |
|---|---|---|
| `min_specialization` | Template specialization with a generic default | Separate trait impls, newtypes, or enum dispatch |
| `portable_simd` | Vector intrinsics and SIMD wrapper libraries | `std::arch` intrinsics, or the `wide` crate |
| `allocator_api` | Custom `std::allocator` types on containers | `bumpalo` or `allocator-api2`; global allocator |

Avoid full `specialization`: it is known to be unsound. `min_specialization` is the restricted subset, and it is still unstable.

```rust
#![feature(min_specialization)]

trait Serialize {
    fn kind(&self) -> &'static str;
}
impl<T> Serialize for T {
    default fn kind(&self) -> &'static str { "generic" }
}
impl Serialize for String {
    fn kind(&self) -> &'static str { "string" }
}
```

## Sanitizers Across C++ and Rust

Instrument both languages, and always pass `--target` so the flags do not apply to build scripts and proc macros. These recipes assume `build.rs` compiles C++ with the `cc` crate, which reads `CXX` and `CXXFLAGS`.

`RUSTDOCFLAGS` must repeat the flags: `cargo test` also builds doctests, which ignore `RUSTFLAGS` and otherwise fail to link or load.

AddressSanitizer (memory errors):

```bash
CC=clang CXX=clang++ CFLAGS="-fsanitize=address" CXXFLAGS="-fsanitize=address" \
RUSTFLAGS="-Zsanitizer=address" RUSTDOCFLAGS="-Zsanitizer=address" \
cargo test --target x86_64-unknown-linux-gnu
```

ThreadSanitizer (data races), which needs an instrumented standard library:

```bash
CC=clang CXX=clang++ CFLAGS="-fsanitize=thread" CXXFLAGS="-fsanitize=thread" \
RUSTFLAGS="-Zsanitizer=thread" RUSTDOCFLAGS="-Zsanitizer=thread" \
cargo test -Zbuild-std --target x86_64-unknown-linux-gnu
```

MemorySanitizer (uninitialized reads), which also needs one:

```bash
CC=clang CXX=clang++ \
CFLAGS="-fsanitize=memory -fsanitize-memory-track-origins" \
CXXFLAGS="-fsanitize=memory -fsanitize-memory-track-origins" \
RUSTFLAGS="-Zsanitizer=memory -Zsanitizer-memory-track-origins" RUSTDOCFLAGS="-Zsanitizer=memory -Zsanitizer-memory-track-origins" \
cargo test -Zbuild-std --target x86_64-unknown-linux-gnu
```

1. Run each sanitizer in its own CI job. They cannot be combined in one binary.
2. MemorySanitizer reports false positives for memory written by uninstrumented code. That includes prebuilt C/C++ libraries and the C++ standard library, so a C++ side that uses `libstdc++` needs an instrumented `libc++`.
3. Use clang rather than GCC: MemorySanitizer is clang-only, and clang's runtimes match the ones Rust uses.
4. Give each sanitizer its own `CARGO_TARGET_DIR` to avoid full rebuilds when switching.

## Miri

```bash
cargo miri test
```

1. By default, Miri stops at the first call into C or C++. Mark those tests `#[cfg_attr(miri, ignore)]`.
2. `-Zmiri-native-lib` can call simple functions in a shared library with a C ABI:

```bash
MIRIFLAGS="-Zmiri-native-lib=$PWD/libshim.so" cargo miri test
```

This is experimental, supports limited argument and return types, and does not check the native code for undefined behavior. Never count it as a substitute for sanitizers.

## Catch Layout Assumptions

`-Zrandomize-layout` shuffles field order in types without a fixed layout. Tests that then fail usually point to a missing `#[repr(C)]`:

```bash
RUSTFLAGS="-Zrandomize-layout -Zlayout-seed=7" RUSTDOCFLAGS="-Zrandomize-layout -Zlayout-seed=7" \
cargo test --target x86_64-unknown-linux-gnu
```

Run it with several seeds.

## Fuzzing

`cargo-fuzz` needs nightly, so the pinned toolchain runs it directly:

```bash
cargo fuzz run parser_diff
```

It enables AddressSanitizer for Rust by default. Build the C++ side with `-fsanitize=address` too, or errors inside C++ will be missed.

## Keep a Way Back to Stable

1. Run a CI job that builds with stable, with nightly features disabled behind a Cargo feature. Allow it to fail only if the project has accepted being nightly-only.
2. Published libraries should build on stable by default. Put nightly code behind an opt-in Cargo feature.
3. At each pin move, check whether any gate in use has been stabilized, renamed, or removed.

```rust
#![cfg_attr(feature = "nightly", feature(portable_simd))]
```

## Checklist

1. Is the nightly pinned to a date in `rust-toolchain.toml`, and used by CMake or Bazel too?
2. Does every feature gate have a reason, tracking issue, and stable fallback?
3. Do ASan, TSan, and MSan jobs instrument both languages?
4. Do tests pass under `-Zrandomize-layout`?
5. Were parity and benchmark gates rerun after the last pin move?
