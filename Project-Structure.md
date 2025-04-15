# Project Structure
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
