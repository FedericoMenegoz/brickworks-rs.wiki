# Bindgen
## Table of content
1. [Setting up](#set-up)
2. [Errors (MacOS)](#errors-with-macos-x86_64)
3. [Warnings](#warnings)

## Set Up
1. Add the `bindgen` dependency in `Cargo.toml`, remember it needs to be under the `build-dependencies` [Official Docs](https://rust-lang.github.io/rust-bindgen/tutorial-1.html)
```
[build-dependencies]
bindgen = "0.71.1"
```
2. Create a `src/c_wrapper/wrapper.h` here you will include all the headers you need from `brickworks`
```C
#ifndef BRICKWORKS_WRAPPER_H
#define BRICKWORKS_WRAPPER_H

#include "../../brickworks/include/bw_common.h"

#endif
```
3. Create `build.rs` in the root: this will be run and we need it to make the binding, for this project we need to handle inline functions see [here](https://github.com/rust-lang/rust-bindgen/discussions/2405)
```rust
use std::path::PathBuf;
use std::process::Command;

use bindgen::Builder;

fn main() {
    let wrapper_path = PathBuf::from("src/c_wrapper/wrapper.h")
        .canonicalize()
        .expect("Cannot canonicalize wrapper path")
        .to_str()
        .expect("The wrapper path is not a valid string.")
        .to_owned();
    let output_path = PathBuf::from(std::env::var("OUT_DIR").unwrap());

    // Path for the static and inline function
    let static_filename = "static_inline_wrapper";
    let static_fns_path = output_path
        .join(static_filename.to_owned() + ".c")
        .to_str()
        .expect("Error joining $OUT_DIR with static fns.")
        .to_owned();

    // This is the path to the object file
    let obj_path = output_path.join(static_filename.to_owned() + ".o");
    // This is the path to the static library file
    let lib_path = output_path.join("lib".to_owned() + static_filename + ".a");

    // Build the bindings
    let bindings = Builder::default()
        .header(&wrapper_path)
        .generate_comments(false)
        .parse_callbacks(Box::new(bindgen::CargoCallbacks::new()))
        .wrap_static_fns(true)
        .wrap_static_fns_path(&static_fns_path)
        .generate()
        .expect("Unable to generate bindings");

    // Compile the generated wrappers into an object file
    let clang_output = std::process::Command::new("clang")
        .arg("-O")
        .arg("-c")
        .arg("-o")
        .arg(&obj_path)
        .arg(&static_fns_path)
        .arg("-include")
        .arg(wrapper_path)
        .output()
        .unwrap();

    if !clang_output.status.success() {
        panic!(
            "Could not compile object file:\n{}",
            String::from_utf8_lossy(&clang_output.stderr)
        );
    }

    // Turn the object file into a static library
    #[cfg(not(target_os = "windows"))]
    let lib_output = Command::new("ar")
        .arg("rcs")
        .arg(lib_path)
        .arg(obj_path)
        .output()
        .unwrap();
    #[cfg(target_os = "windows")]
    let lib_output = Command::new("LIB")
        .arg(obj_path)
        .arg(format!(
            "/OUT:{}",
            out_dir_path
                .join("lib".to_owned() + static_filename + ".lib")
                .display()
        ))
        .output()
        .unwrap();
    if !lib_output.status.success() {
        panic!(
            "Could not emit library file:\n{}",
            String::from_utf8_lossy(&lib_output.stderr)
        );
    }
    // So that cargo can find the brickworks wrapped library for inline static
    println!("cargo:rustc-link-search=native={}", output_path.display());
    // Tell cargo to statically link against the static wrapper
    println!("cargo:rustc-link-lib=static={}", static_filename);

    // Write the rust bindings
    bindings
        .write_to_file(output_path.join("bindings.rs"))
        .expect("Cound not write bindings to the Rust file");
}
```
4. Run: 
```bash
RUSTFLAGS="-Clinker-plugin-lto -Clinker=clang -Clink-arg=-fuse-ld=lld" cargo build --release
```
5. Modify the `src/c_wrapper/mod.rs`:
```rust
include!(concat!(env!("OUT_DIR"), "/bindings.rs"));
```
You should now be able to call all the functions from the included modules in `src/c_wrapper/wrapper.h`.

---

## Errors with macOs (x86_64)

### LDD not installed

Running:
```bash
RUSTFLAGS="-Clinker-plugin-lto -Clinker=clang -Clink-arg=-fuse-ld=lld" cargo build --release
```
May produce
```
clang: error: invalid linker name in argument '-fuse-ld=lld'
```

As stated [here](https://stackoverflow.com/questions/66081944/invalid-linker-name-in-argument-fuse-ld-lld) check with:
```bash
brew info llvm
```
If the output mention LLD being separate:
```
LLD is now provided in a separate formula:
  brew install lld
```
Run:
```bash
brew install lld
```

### LLD unknown arguments
This may be specific to x86_64:
```
ld64.lld: error: unknown argument '-plugin-opt=O0'
          ld64.lld: error: unknown argument '-plugin-opt=mcpu=penryn'
```
See [this issue](https://github.com/rust-lang/rust/issues/60059) for a workaround.

---

## Warnings
### Naming Conventions
The generated bindings will not follow Rust naming conventions. To silence the warnings, add to `src/c_wrapper/mod.rs`:

```rust
#![allow(non_upper_case_globals)]
#![allow(non_camel_case_types)]
#![allow(non_snake_case)]

include!(concat!(env!("OUT_DIR"), "/bindings.rs"));
```

### Not FFI safe

You may see this warning:

```
warning: `extern` block uses type `u128`, which is not FFI-safe
```

See [this StackOverflow thread](https://stackoverflow.com/questions/63526076/what-to-do-about-warning-extern-block-uses-type-u128-which-is-not-ffi-safe) and [this post](https://blog.rust-lang.org/2024/03/30/i128-layout-update.html). You can silence it with:

```rust
#![allow(improper_ctypes)]
```

However, this suppresses other potentially important issues, so use with caution.
