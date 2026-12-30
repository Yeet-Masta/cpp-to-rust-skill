# FFI and Unsafe Boundaries

Use this reference when incremental migration requires C++ and Rust to coexist.

## Boundary Rules

1. Keep FFI interfaces narrow and versioned.
2. Avoid exposing Rust-specific types directly over C ABI boundaries.
3. Use `#[repr(C)]` for shared structs and document layout assumptions.
4. Convert Rust panics and C++ exceptions to explicit error codes/results before they reach the boundary.
5. Define ownership transfer rules for every pointer argument and return value.

## Choosing a Binding Tool

| Situation | Tool | Watch out for |
|---|---|---|
| C++ and Rust call each other, and you control the interface | `cxx` | Interface is declared by hand in a bridge module; supports a fixed set of shared types |
| Rust calls a large existing C++ API | `autocxx` | Generates `cxx` bindings from headers; complex templates may still need wrappers |
| Rust calls a C API (or a C shim over C++) | `bindgen` | Output is raw `unsafe`; limited C++ support, so do not point it at template-heavy headers |
| C or C++ calls a Rust `extern "C"` API | `cbindgen` | Generates headers only; you still design the C ABI and ownership rules |
| Other languages also need the Rust API | `diplomat` | Exposes Rust to other languages, not the reverse |
| Tiny, stable surface (a few functions) | Hand-written `extern "C"` | Signatures are not checked across languages; add boundary tests |

**Default**: use `cxx` for C++ <-> Rust seams, and `bindgen`/`cbindgen` when the seam is already a C API. Do not hand-write declarations that a tool can generate.

C2Rust translates C, not C++, and its output is unsafe, non-idiomatic Rust. Treat it as a starting point for C modules only.

## Unsafe Containment Strategy

1. Place all raw-pointer and FFI interaction in dedicated boundary modules.
2. Provide safe wrappers with validated preconditions.
3. Add `// SAFETY:` comments for each unsafe block with concrete invariants.
4. Unit test wrappers with valid and invalid input shapes.

## Interop Transition Patterns

1. Keep existing C++ API stable while swapping implementation internals to Rust.
2. Use adapter layers to translate C++ structures into Rust domain types.
3. Decommission adapter paths once native Rust callers are available.

## ABI and Linking

### Symbol Mangling

- Rust's default mangling scheme is unstable and changes between compiler versions.
- For hand-written FFI, use `extern "C"` plus `#[unsafe(no_mangle)]` to produce C-compatible symbols.
- The 2024 edition requires the `#[unsafe(no_mangle)]` form; bare `#[no_mangle]` is a compile error. Editions 2015-2021 accept both (Rust 1.82+).
- The 2024 edition also requires import blocks to be written `unsafe extern "C" { ... }`.
- Marking the function itself `unsafe` is a separate decision: do it when callers must uphold preconditions, such as pointer validity.

### Rust Has No Stable ABI

Every compiler version can change struct layout, vtable format, and calling conventions. For cross-language shared types:

1. Always use `#[repr(C)]` on structs and enums shared across FFI.
2. Use `#[repr(transparent)]` for single-field wrapper types.
3. Never pass Rust-specific types (`Vec`, `String`, `Box`) directly across FFI. Convert to C-compatible representations (`*const T`, `*mut c_char`, raw pointers + length).

### Platform-Specific Linking

| Platform | C++ stdlib | Link flag in build.rs |
|---|---|---|
| Linux (GCC) | libstdc++ | `cargo:rustc-link-lib=dylib=stdc++` |
| macOS (Clang) | libc++ | `cargo:rustc-link-lib=dylib=c++` |
| Windows (MSVC) | MSVCRT | Linked automatically; match `/MT` vs `/MD` CRT mode |

When both static and dynamic libraries exist in the same directory, the linker prefers the dynamic library. To force static linking, prefer `cargo:rustc-link-lib=static=<name>` in `build.rs`.

### CRT Mode Matching (Windows)

C++ and Rust code linked into the same binary must use the same CRT linking mode:
- `/MT` (static CRT) = `+crt-static` in Rust
- `/MD` (dynamic CRT) = default Rust on MSVC

Mismatches cause linker errors or runtime crashes from heap mismatch.

### Panic Handling Across FFI

Since Rust 1.81, a panic that escapes an `extern "C"` function aborts the process. On older toolchains it is undefined behavior. Pick one policy for the whole binary:

**Option A: report an error to the caller.** Keep the default `panic = "unwind"` and catch panics at every entry point:

```rust
/// # Safety
/// `input` must point to `len` readable bytes and `out` must be writable.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn my_ffi_sum(input: *const u8, len: usize, out: *mut u64) -> i32 {
    if input.is_null() || out.is_null() {
        return -1;
    }
    let result = std::panic::catch_unwind(|| {
        // SAFETY: the caller guarantees `input` points to `len` readable bytes.
        let bytes = unsafe { std::slice::from_raw_parts(input, len) };
        bytes.iter().map(|&b| u64::from(b)).sum::<u64>()
    });
    match result {
        Ok(sum) => {
            // SAFETY: `out` is non-null and the caller guarantees it is writable.
            unsafe { out.write(sum) };
            0
        }
        Err(_) => -2, // panic
    }
}
```

**Option B: any panic kills the process.** Set the abort strategy when no recovery is needed:

```toml
[profile.release]
panic = "abort"
```

Do not combine them: under `panic = "abort"`, `catch_unwind` never catches anything, so Option A's error path silently becomes a crash of the C++ host.

### C++ Exceptions Entering Rust

Never let a C++ exception unwind into Rust through `extern "C"`; `catch_unwind` does not turn it into a recoverable error. Either:

1. Catch on the C++ side and return an error code:

```cpp
extern "C" int parse_c(const uint8_t* data, size_t len, Out* out) noexcept {
    try {
        *out = parse(data, len);
        return 0;
    } catch (const std::exception&) {
        return 1;
    } catch (...) {
        return 2;
    }
}
```

2. Or use `cxx` and declare the C++ function as returning `Result<T>`. A thrown exception then becomes `Err(cxx::Exception)`. If the function is *not* declared as returning `Result`, a throw calls `std::terminate`.

In the other direction, a `cxx` Rust function returning `Err` throws `rust::Error` in C++, while a Rust panic aborts the process.

## Review Checklist

1. Is every `unsafe` block justified and localized?
2. Are aliasing, lifetime, and thread-safety assumptions documented?
3. Are FFI inputs validated before dereference?
4. Is one panic strategy chosen for the binary, and is it tested?
5. Are all shared types `#[repr(C)]`?
6. Is platform-specific linking handled in `build.rs`?
7. If using `panic = "unwind"`, are panics caught at every FFI entry point?
8. Is the CRT mode consistent across C++ and Rust (Windows)?
9. Can any C++ function called from Rust throw, and is that handled on the C++ side or by `cxx`?
