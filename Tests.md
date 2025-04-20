# Cargo Test

Read the [Documentation](https://doc.rust-lang.org/cargo/commands/cargo-test.html).

## Usefull Commands

1. Get the output `cargo test -- --nocapture`
2. Run test for only one module `cargo test module_name`
>_Example_: `cargo test one_pole_wrapper` will run all the test in each sub module of `one_pole_wrapper`
3. Run only a specific test `cargo test test_name` this will run all the test that will match with `test_name` string filter
>_Example_: `cargo test new` will run all the test like `new_something` or `something_new`
4. Run only a specific test on a specific module `cargo test module_name::tests::test_name`
>_Example_: `cargo test one_pole_wrapper::tests::new` will run all the test which begin with `new` inside the `tests` module of `one_pole_wrapper` module.

