# Project Structure
## Main Structure
This is the main stucture of the project:
- `brickworks` is the submodule of the `Brickworks` library written in c ([link](https://www.orastron.com/algorithms))
- `src` is divided in the c wrapper (with [Bindgen](https://github.com/rust-lang/rust-bindgen)) and the rust native implementation
```
brickworks-rs/
├── brickworks/                         # @Brickworks submodule (C library)
├── src/                                # Main source code for Rust implementation
│   ├── c_wrapper/                      # FFI wrapper for the C library
│   │   ├── mod.rs                      # Module entry point for the FFI wrapper
│   │   ├── one_pole_wrapper.rs         # Safe interface to wrapped bw_one_pole
│   │   ├── ....                        
│   │   ├── wrapper.h                   # Header file to include for C bindings
│   ├── native/                         # Pure Rust implementation of algorithms and structures
│   │   ├── common.rs                   # Common module
│   │   ├── mod.rs                      # Module entry point for native implementations
│   │   ├── one_pole.rs                 # OnePole module native implementation
│   │   ├── ....                        
│   ├── lib.rs                          # Main Rust API, exposes both native and wrapped C functions
├── Cargo.toml                          # Cargo configuration for the Rust project
├── build.rs                            # Rust build script to generate C bindings using bindgen
├── README.md                           # Project documentation and overview
```

## C Wrapper
This module will contain all the bindings from the Brickworks library. To provide a safe interface to the unsafe auto-generated bindings, each module from the original library will be wrapped, exposing a safe Rust API. This allows for easier testing with the native implementation.