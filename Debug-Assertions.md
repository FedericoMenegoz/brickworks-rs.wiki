# Debug Assertions

This is a quick analysis to understand which C sanity checks we actually need in Rust—and which ones we can throw away because Rust already yells at us before we even have a chance to mess up.

## bw_one_pole_coeffs bw_one_pole_state
Let's consider `bw_one_pole_coeffs` and `bw_one_pole_state` (I will refer to all functions and structures without the `bw_one_pole` prefix for brevity):

```c
struct bw_one_pole_coeffs {
#ifdef BW_DEBUG_DEEP
	uint32_t			hash;
	enum bw_one_pole_coeffs_state	state;
	uint32_t			reset_id;
#endif

	// Coefficients
	...

	// Parameters
	...
};

struct bw_one_pole_state {
#ifdef BW_DEBUG_DEEP
	uint32_t	hash;
	uint32_t	coeffs_reset_id;
#endif

	// States
	float		y_z1;
};
``` 

### `coeffs->hash` and `state->hash`

The hash is initialized in `init()` with a hash function defined in `bw_common` that returns the SDBM hash of the string _"bw_one_pole"_. It is then used to initialize `coeffs->reset_id = coeffs->hash + 1` and checked every time in the function `coeffs_is_valid()` when `BW_DEBUG_DEEP` is defined.

While this is needed in the C implementation to check if the coeffs struct is actually the intended one (as it is passed as a ptr), in the Rust implementation this is **enforced by design** as it is a method of the struct.

The argument is similar for the state struct as the function only accepts `OnePoleState`.

### `coeffs->state`, `coeffs->reset_id` and `state->coeffs_reset_id`

```c
#ifdef BW_DEBUG_DEEP
enum bw_one_pole_coeffs_state {
	bw_one_pole_coeffs_state_invalid,
	bw_one_pole_coeffs_state_init,
	bw_one_pole_coeffs_state_set_sample_rate,
	bw_one_pole_coeffs_state_reset_coeffs
};
#endif
```

`coeffs->state` is used to determine which state the coefficients are in. It will abort (when `BW_ASSERT_DEEP` is defined) when the flow does not follow the expected sequence:

```mermaid
graph TD;
    init[init] --> set_sample_rate[set_sample_rate];
    set_sample_rate --> mandatory[["reset_coeffs → reset_state"]];
    mandatory --> update_coeffs_ctrl[update_coeffs_ctrl];
    mandatory --> process[process];
    
```

To keep this simple, the flowchart only shows the direction after initialization. Once in `coeffs_state_reset_coeffs` you can call any function, with the only constraint that if you call `reset_coeffs` you need to call `reset_state` for each state, as `coeffs->reset_id` is checked to be equal to `state->coeffs_reset_id`.

This constraint actually makes sense to port into Rust as it is not automatically checked and could be implemented:
- in the same way using conditional compilation `#[cfg(debug_assertions)]`, which may mess up readability a little, but ensures that on release there will be no cost caused by it
- find some Rust design pattern that enforces this flow like a builder pattern or state machine pattern, but needs benchmarking as efficiency is the boss in DSP

## Debug Assertions Analysis

### `coeffs_is_valid()`

```c
static inline char bw_one_pole_coeffs_is_valid(
		const bw_one_pole_coeffs * BW_RESTRICT coeffs) {
	BW_ASSERT(coeffs != BW_NULL);

#ifdef BW_DEBUG_DEEP
    // 🗑️
	if (coeffs->hash != bw_hash_sdbm("bw_one_pole_coeffs"))
		return 0;
    // not sure yet
	if (coeffs->state < bw_one_pole_coeffs_state_init || coeffs->state > bw_one_pole_coeffs_state_reset_coeffs)
		return 0;
#endif
    // all rest 👍🏻
	if (bw_is_nan(coeffs->cutoff_up) || coeffs->cutoff_up < 0.f)
		return 0;
	if (bw_is_nan(coeffs->cutoff_down) || coeffs->cutoff_down < 0.f)
		return 0;
	if (!bw_is_finite(coeffs->sticky_thresh) || coeffs->sticky_thresh < 0.f || coeffs->sticky_thresh > 1e18f)
		return 0;
	if (coeffs->sticky_mode != bw_one_pole_sticky_mode_abs && coeffs->sticky_mode != bw_one_pole_sticky_mode_rel)
		return 0;

#ifdef BW_DEBUG_DEEP
	if (coeffs->state >= bw_one_pole_coeffs_state_set_sample_rate) {
		if (!bw_is_finite(coeffs->fs_2pi) || coeffs->fs_2pi <= 0.f)
			return 0;
	}

	if (coeffs->state >= bw_one_pole_coeffs_state_reset_coeffs) {
		if (!bw_is_finite(coeffs->mA1u) || coeffs->mA1u < 0.f || coeffs->mA1u > 1.f)
			return 0;
		if (!bw_is_finite(coeffs->mA1d) || coeffs->mA1d < 0.f || coeffs->mA1d > 1.f)
			return 0;
		if (!bw_is_finite(coeffs->st2) || coeffs->st2 < 0.f)
			return 0;
	}
#endif

	return 1;
}
```

> **Note**: It is not clear why the function body has conditional blocks depending on `BW_DEBUG_DEEP`, as all calls are made from `BW_ASSERT_DEEP` which, according to the [Orastron documentation](https://www.orastron.com/algorithms/bw_common#bw_assert_and_bw_assert_deep), seems to be stripped away if `BW_ASSERT_DEEP` is not defined. In other words, this function is never called without `BW_ASSERT_DEEP`.

**In Rust**:
- 🗑️ `coeffs != BW_NULL` is unnecessary in safe Rust because **references are always non-null** and the compiler guarantees they cannot dangle. Using `&self` or `&mut self` already ensures the pointer is valid, so no runtime null check is needed.
- 🗑️ Hash checks are unnecessary as the method is called from within the struct
- 👍🏻 Keep the float range and finite checks, since floats can still contain invalid values. Even if these checks are also performed in the setter, this can help catch bugs when refactoring or updating the code

### `state_is_valid()`

Same that is applied to `coeffs_is_valid()`.

```c
static inline char bw_one_pole_state_is_valid(
		const bw_one_pole_coeffs * BW_RESTRICT coeffs,
		const bw_one_pole_state * BW_RESTRICT  state) {
    // 🗑️
	BW_ASSERT(state != BW_NULL);

#ifdef BW_DEBUG_DEEP
    // 🗑️
	if (state->hash != bw_hash_sdbm("bw_one_pole_state"))
		return 0;
    // 👍🏻
	if (coeffs != BW_NULL && coeffs->reset_id != state->coeffs_reset_id)
		return 0;
    #endif

	(void)coeffs;

    // 👍🏻
	return bw_is_finite(state->y_z1);
}
```

### `reset_state_multi` 

```c
static inline void bw_one_pole_reset_state_multi(
		const bw_one_pole_coeffs * BW_RESTRICT              coeffs,
		bw_one_pole_state * BW_RESTRICT const * BW_RESTRICT state,
		const float *                                       x_0,
		float *                                             y_0,
		size_t                                              n_channels) {
            [...]
            // 1) checks if states point to different memory addresses -> 🗑️ 
            #ifndef BW_NO_DEBUG
                for (size_t i = 0; i < n_channels; i++)
                    for (size_t j = i + 1; j < n_channels; j++)
                        BW_ASSERT(state[i] != state[j]);
            #endif
            [...]
            // 2) finite checks on y_0 👍🏻
            BW_ASSERT_DEEP(y_0 != BW_NULL ? bw_has_only_finite(y_0, n_channels) : 1);
}
```

1. In Rust, when you pass `states: &mut [OnePoleState]`, you are giving the function a **mutable reference to a slice of `OnePoleState` structs**. Each element of the slice is guaranteed to have its **own distinct memory**, and Rust's borrow checker ensures **you cannot create more than one mutable reference to the same element at the same time**. This means the kind of pointer aliasing bug that C needs to check for with `BW_ASSERT(state[i] != state[j])` **cannot happen in safe Rust**.

```rust
#[inline(always)]
pub fn reset_state_multi(
    &mut self,
    states: &mut [OnePoleState],
    x0: &[f32; N_CHANNELS],
    y0: Option<&mut [f32; N_CHANNELS]>,
) { [...] }
```

2. Validity checks need to be carried over in Rust as well

### `process_multi`

Similarly in `process_multi`, the assertions to be ported are 1), 2) and 3) validity checks:

```c
static inline void bw_one_pole_process_multi(
		bw_one_pole_coeffs * BW_RESTRICT                    coeffs,
		bw_one_pole_state * BW_RESTRICT const * BW_RESTRICT state,
		const float * const *                               x,
		float * const *                                     y,
		size_t                                              n_channels,
		size_t                                              n_samples) {
            #ifndef BW_NO_DEBUG
                for (size_t i = 0; i < n_channels; i++) {
                    BW_ASSERT(state[i] != BW_NULL);
                    //  1) State validity checks 👍🏻
                    BW_ASSERT_DEEP(bw_one_pole_state_is_valid(coeffs, state[i]));
                }
                for (size_t i = 0; i < n_channels; i++)
                    for (size_t j = i + 1; j < n_channels; j++)
                        BW_ASSERT(state[i] != state[j]);
            #endif
                BW_ASSERT(x != BW_NULL);
            #ifndef BW_NO_DEBUG
                for (size_t i = 0; i < n_channels; i++) {
                    BW_ASSERT(x[i] != BW_NULL);
                    //  2) Input validity checks 👍🏻
                    BW_ASSERT_DEEP(bw_has_only_finite(x[i], n_samples));
                }
                if (y != BW_NULL) {
                    for (size_t i = 0; i < n_channels; i++)
                        for (size_t j = i + 1; j < n_channels; j++)
                            BW_ASSERT(y[i] == BW_NULL || y[j] == BW_NULL || y[i] != y[j]);
                    for (size_t i = 0; i < n_channels; i++)
                        for (size_t j = 0; j < n_channels; j++)
                            BW_ASSERT(i == j || x[i] != y[j]);
                }
            #endif
            [...]
            #ifndef BW_NO_DEBUG
                for (size_t i = 0; i < n_channels; i++) {
                    BW_ASSERT_DEEP(bw_one_pole_state_is_valid(coeffs, state[i]));
                    // 3) Output validity checks 👍🏻
                    BW_ASSERT_DEEP(y != BW_NULL && y[i] != BW_NULL ? bw_has_only_finite(y[i], n_samples) : 1);
                }
            #endif
}
```

## Summary

**Unnecessary in Rust:**
- **Null pointer checks**: Rust references are guaranteed non-null by the type system
- **Type hash validation**: Method calls on structs ensure type correctness at compile time
- **Memory aliasing checks**: The borrow checker prevents multiple mutable references to the same data

**Still valuable to port:**
- **Float validity checks**: NaN and infinity values can still occur and should be validated
- **Range validation**: Parameter bounds checking remains important for correctness
- **State machine validation**: The initialization flow constraints should be preserved, potentially using `#[cfg(debug_assertions)]` or Rust's type system patterns
