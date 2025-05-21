## Todo
### Efficiency
- [ ] read the [Rust Performance Book](https://nnethercote.github.io/perf-book/benchmarking.html)
- ~~[X] add `#[inline(always)]` as in bw~~

### Safety Assertions and Debug
- [ ] port relevant assertions from the C version (`bw`), for instance in `bw` they check if the sample rate is set only on BW_ASSERT_DEEP
- [ ] remove the various `allow(condition(bad code))` when the module is implemented
- ~~[X] replace `assert!` with `debug_assert!` where appropriate to exclude checks in release builds~~
- ~~[X] annotate `should_panic` tests with `#[cfg(debug_assertions)]` when using `debug_assert!`~~
- ~~[X] add `#[cfg(debug_assertions)]` before calling custom `assert_*` functions to omit them in release builds~~

### API
- [ ] review and apply relevant parts of the [Rust API guidelines](https://rust-lang.github.io/api-guidelines)
- ~~[X] update `OnePoleWrapper.process()` method signature for the `y` output buffer from `Option<&mut [&mut [f32]]>` to `Option<&mut [Option<&mut [f32]>]>` so wrapper and native will be identical... and would be nice to understand why do we need the second `Option`~~
- ~~[X] implement `Default` trait for `OnePole`~~

### Project structure 
- ~~[X] consider merging `src/global.rs` into `src/native/common.rs` and remove their use from OnePoleWrapper~~
- [ ] ~~find a place for unit testing~~  I decided not to, here is a nice [discussion](https://www.reddit.com/r/rust/comments/1bkgypt/is_there_a_way_around_there_to_put_rustlang_unit/)
### Docs
- [ ] don't forget the docs!
### Style
- ~~[X] update error messages to use lowercase consistently~~
- ~~[X] change `get_yz1` to `get_y_z1` in `one_pole.rs` and `one_pole_wrapper.rs`~~
- ~~[X] uniform `x_0` and `y_0` or `x0` and `y0` don't use both!~~

## Roadmap

### Distortion effect [bw_dist](https://www.orastron.com/algorithms/bw_dist)
The submodules below are listed in topological order based on their dependency graph.

#### Common definitions `bw_common`
- [X] `bw_common` wrapper
- [X] `bw_common` port skeleton and TDD
- [X] `bw_common` port implementation
- [X] `bw_common` testing

#### One-pole lowpass filter `bw_one_pole`
- [X] `bw_one_pole` wrapper
- [X] `bw_one_pole` port skeleton and TDD
- [X] `bw_one_pole` port implementation
- [X] `bw_one_pole` testing
- [ ] `bw_one_pole` documentation

#### Antialiased hard clipper `bw_clip`
- [ ] `bw_clip` wrapper
- [ ] `bw_clip` port skeleton and TDD
- [ ] `bw_clip` port implementation
- [ ] `bw_clip` testing

#### Gain module `bw_gain`
- [ ] `bw_gain` wrapper
- [ ] `bw_gain` port skeleton and TDD
- [ ] `bw_gain` port implementation
- [ ] `bw_gain` testing

#### Antialiased tanh-based saturation `bw_satur`
- [ ] `bw_satur` wrapper
- [ ] `bw_satur` port skeleton and TDD
- [ ] `bw_satur` port implementation
- [ ] `bw_satur` testing

#### First-order lowpass filter `bw_lp1`
- [ ] `bw_lp1` wrapper
- [ ] `bw_lp1` port skeleton and TDD
- [ ] `bw_lp1` port implementation
- [ ] `bw_lp1` testing

#### First-order highpass filter `bw_hp1`
- [ ] `bw_hp1` wrapper
- [ ] `bw_hp1` port skeleton and TDD
- [ ] `bw_hp1` port implementation
- [ ] `bw_hp1` testing

#### State variable filter `bw_svf`
- [ ] `bw_svf` wrapper
- [ ] `bw_svf` port skeleton and TDD
- [ ] `bw_svf` port implementation
- [ ] `bw_svf` testing

#### Second-order multimode filter `bw_mm2`
- [ ] `bw_mm2` wrapper
- [ ] `bw_mm2` port skeleton and TDD
- [ ] `bw_mm2` port implementation
- [ ] `bw_mm2` testing

#### Second-order peak filter `bw_peak`
- [ ] `bw_peak` wrapper
- [ ] `bw_peak` port skeleton and TDD
- [ ] `bw_peak` port implementation
- [ ] `bw_peak` testing

#### Distortion `bw_dist`
- [ ] `bw_dist` wrapper
- [ ] `bw_dist` port skeleton and TDD
- [ ] `bw_dist` port implementation
- [ ] `bw_dist` testing
