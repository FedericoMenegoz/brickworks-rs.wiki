# Build the plugin with nih_plug
>All the code can be found in this [repository](https://github.com/FedericoMenegoz/Brickworks-rs-plugin).
## Table of content
1. [Setting up the project](#setting-up-the-project)
2. [Implementing the Plugin](#implementing-the-plugin)
3. [Build and Test the Plugin in a DAW](#build-and-test-the-vst3clap-in-a-daw)
4. [Standalone](#standalone-debugging)
## Setting up the project
This [video](https://www.youtube.com/watch?v=NWVsZHl_J-I) will tell you what boiler plate you need to get started, I reported everything here anyway:
1. Create a new library project `cargo new --lib one_pole_plugin`
2. Modify the `Cargo.toml`
```toml
[package]
name = "one_pole_plugin"
version = "0.1.0"
edition = "2024"

[dependencies]
nih_plug = { git = "https://github.com/robbert-vdh/nih-plug.git", features = [
    # Enables runtime checks during audio processing to ensure no 
    # memory allocations happen where they shouldn't as in 
    # the processing function
	"assert_process_allocs", 
	# Allows building the plugin as a standalone application
	# useful for testing/debugging without loading into a DAW
    "standalone"    
]}

brickworks-rs = { git = "https://github.com/FedericoMenegoz/brickworks-rs.git" }

[lib]
crate-type = [
	# Needed for building a dynamic library (shared object) 
	# compatible with VST3 plugin formats
	"cdylib",
	# Lets you also use this crate as a normal Rust library, 
	# needed for the standalone
	"lib"
]

[workspace]
# xtask is the only boilerplate needed, it will run
# an automation script for the build
members = ["xtask"]
```

3. For convenience, create a `.cargo/config.toml` file and add the following:

```toml
[alias]
xtask = "run --package xtask --release --"
```

This lets you run your `xtask` commands more easily. For example, to bundle the plugin, you can simply run:

```bash
cargo xtask bundle one_pole_plugin --release
```

Or omit `--release` to build in debug mode:

```bash
cargo xtask bundle one_pole_plugin
```
4. From the root create a new bin project for xtask 
```bash
cargo new xtask
```
5. modify `xtask/Cargo.toml`
```toml
[package]
name = "xtask"
version = "0.1.0"
edition = "2024"

[dependencies]
nih_plug_xtask = { git = "https://github.com/robbert-vdh/nih-plug.git" }
```
6. modify `xtask/src/main.rs`
```rust
fn main() -> nih_plug_xtask::Result<()> {
	nih_plug_xtask::main()
}
```

This is all the boilerplate needed.

---
## Implementing the plugin

Check the [docs](https://nih-plug.robbertvanderhelm.nl/nih_plug/) and the [examples](https://github.com/robbert-vdh/nih-plug?tab=readme-ov-file#example-plugins) to understand how to use the framework. Here, I mainly show how I adapted the one_pole_wrapper from brickworks-rs.

---
### Main struct `OnePoleFilterPlugin`
```rust
pub struct OnePoleFilterPlugin {
    params: Arc<OnePoleFilterParams>,
    filter: Option<Box<dyn OnePoleWrapperTrait>>,
    input_buffer: Vec<Vec<f32>>,
}
```
#### `params`
The main struct need to have a `params` field of the type [Arc](https://doc.rust-lang.org/std/sync/struct.Arc.html), this is basically a smart pointer that stand for _Atomically Reference Counted_. This is needed to be able to share the parameters between the audio thread and the UI thread, also it will allow to save and load presets from the DAW. Other than `params` we can add anything we want.
#### Extra fields
- `filter` field will hold the wrapped filter from `brickworks-rs`
-  `input_buffer` will be used to copy the buffer and pass it to the `process` of `brickworks-rs` 

##### `OnePoleWrapperTrait`

I've introduced a `OnePoleWrapperTrait` to abstract over `OnePoleWrapper<N>`, allowing the channel count to be determined dynamically at runtime during the `initialize` phase.  
This approach lets me keep a `Default` implementation while deferring the channel-specific setup.  
All methods that need to be used on `OnePoleWrapper` will need to be added to this trait.
```rust
trait OnePoleWrapperTrait: Send {
    fn set_sample_rate(&mut self, rate: f32);
    fn set_cutoff(&mut self, cutoff: f32);
    fn process(&mut self, input: &[&[f32]], output: Option<&mut[&mut[f32]]>, n_samples: usize);
}

impl<const N: usize> OnePoleWrapperTrait for OnePoleWrapper<N> {
    fn set_sample_rate(&mut self, rate: f32) {
        self.set_sample_rate(rate);
    }

    fn set_cutoff(&mut self, cutoff: f32) {
        self.set_cutoff(cutoff);
    }

    fn process(&mut self, input: &[&[f32]], output: Option<&mut[&mut[f32]]>, n_samples: usize) {
        self.process(input, output, n_samples);
    }
    
    fn reset(&mut self) {
        self.reset(None, None);
    }
}
```
---

### Param struct `OnePoleFilterParams`
```rust
#[derive(Params)]
pub struct OnePoleFilterParams {
    #[id = "cutoff"]
    pub cutoff: FloatParam
}
```
This is another struct that is needed for _nih_plug_ to add the boilerplate to make the plugin stateful, load and save preset by the DAW etc. `#[id = "cutoff"]` attribute assigns the identifier "cutoff" to this parameter, which is used in the plugin’s interface.

---
### Default Constructors 
Both `OnePoleFilterPlugin` and `OnePoleFilterParams` needs to implement the [Default trait](https://doc.rust-lang.org/std/default/trait.Default.html).

---

#### `OnePoleFilterPlugin`

- `filter` is initialized as `None` because it depends on the number of channels, which is only known at runtime. It will be properly set up in the `initialize` function.
- `input_buffer` is pre-allocated using `MAX_CHANNELS` and `MAX_SAMPLES`. This allows most of the memory allocation to happen up front. During `initialize`, the buffer can be resized to match the host's actual configuration.

```rust
impl Default for OnePoleFilterPlugin {
    fn default() -> Self {
        let mut input_buffer = Vec::with_capacity(MAX_CHANNELS);
        for _ in 0..MAX_CHANNELS {
            input_buffer.push(Vec::with_capacity(MAX_SAMPLES));
        }

        Self { 
            params: Arc::new(OnePoleFilterParams::default()),
            filter: None,
            input_buffer,
        }
    }
}
```

#### `OnePoleFilterParams`

`nih_plug` provides its own parameter types with useful features:

- `FloatRange::Skewed` is ideal for frequency parameters because it adjusts control sensitivity across the range:
  - `Factor between 0–1`: Compresses the high end (more precision at low frequencies)
  - `Factor > 1.0`: Compresses the low end (more precision at high frequencies)  
  For frequency controls, we want more precision in the low range, so a factor between `0–1`.

- `SmoothingStyle` helps prevent clicks or pops caused by abrupt parameter changes. The `Exponential` variant seems well-suited for smoothing filter cutoff values.

```rust
impl Default for OnePoleFilterParams {
    fn default() -> Self {
        Self {
            cutoff: FloatParam::new(
                // Name
                "cutoff",          
                // Default value
                20000.0,           
                // Range of valid values
                FloatRange::Skewed {     
                    min: 20.0,
                    max: 20000.0,
                    factor: 0.3,
                },
            ).with_smoother(
                SmoothingStyle::Exponential(20.0)
            ).with_unit(" Hz"),
        }
    }
}
```

---
### Implement the `Plugin` trait
The final step to integrate with `nih_plug` is to implement the [Plugin trait](https://nih-plug.robbertvanderhelm.nl/nih_plug/plugin/trait.Plugin.html).

#### `initialize`
This is the only method where memory allocation is allowed. At this point, you have access to the buffer size and number of channels provided by the host, so we can:
- Allocate the `OnePoleWrapper` with the correct number of channels
- Resize and prepare the `input_buffer` to match the host configuration
- Set the sample rate
```rust
fn initialize(
    &mut self,
    audio_io_layout: &AudioIOLayout,
    buffer_config: &BufferConfig,
    _context: &mut impl InitContext<Self>,
) -> bool {
    let n_channels = audio_io_layout
        .main_input_channels
        .map(|c| c.get())
        .expect("Must have some channels!") as usize;

    self.filter = match n_channels {
        1 => Some(Box::new(OnePoleWrapper::<1>::new())),
        2 => Some(Box::new(OnePoleWrapper::<2>::new())),
        _ => panic!("Unsupported channel count"),
    };

    if let Some(filter) = &mut self.filter {
        filter
            .set_sample_rate(buffer_config.sample_rate);
    }

    for i in 0..n_channels {
        if i >= self.input_buffer.len() {
            self.input_buffer
                .push(
                    vec![0.0; buffer_config.max_buffer_size as usize]);
        } else {
            self
                .input_buffer[i]
                .resize(buffer_config.max_buffer_size as usize, 0.0);
        }
    }
    true
}
```


#### `process`
As stated in the [docs](https://nih-plug.robbertvanderhelm.nl/nih_plug/buffer/struct.Buffer.html):
> The audio buffers used during processing. This contains the output audio output buffers with the inputs already copied to the outputs. You can either use the iterator adapters to conveniently and efficiently iterate over the samples, or you can do your own thing using the raw audio buffers.

Brickworks `process` function takes both input and output buffers, where the output can be `BW_NULL` (`null` or `nullptr`). 
So in order to be compatible with the `brickworks` implementation I added the `input_buffer` to the `OnePoleFilterPlugin` struct to copy the input from the provided buffer. I then use the original buffer as the output, since `nih-plug` conveniently gives access to raw pointers, which matches the way Brickworks expects to process audio.
```rust
fn process(
        &mut self,
        buffer: &mut Buffer,
        _aux: &mut AuxiliaryBuffers,
        _context: &mut impl ProcessContext<Self>,
    ) -> ProcessStatus {
        let n_samples = buffer.samples();
        self.filter
            .as_mut()
            .expect("One Pole Wrapper must be initialized by now.")
            .set_cutoff(self.params.cutoff.value());

        for (sample_index, samples_channel) in 
            buffer.iter_samples().enumerate() {
                for (channel_index, sample) in samples_channel.into_iter().enumerate() {
                    self.input_buffer[channel_index][sample_index] = *sample
            }
        }

        self.filter
            .as_mut()
            .expect("One Pole Wrapper must be initialized by now.")
            .process(&self.input_buffer, Some(buffer.as_slice()), n_samples);

        ProcessStatus::Normal
    }
```

#### `reset`
From the [docs](https://nih-plug.robbertvanderhelm.nl/nih_plug/plugin/trait.Plugin.html#method.reset):
>Clear internal state such as filters and envelopes. This is always called after [`initialize`](https://docs.rs/nih_plug/0.0.0/nih_plug/plugin/trait.Plugin.html#method.initialize), and it may also be called at any other time from the audio thread. You should thus not do any allocations in this function.
```rust
    fn reset(&mut self) {
        if let Some(filter) = &mut self.filter {
            filter.as_mut().reset();
        }
    }
```

#### `param`
This is a required method that just help sharing the parameters between threads.
```rust
    fn params(&self) -> Arc<dyn Params> {
        self.params.clone()
    }
```

---

## Build and Test the VST3/CLAP in a DAW

1. Run the following command to build the plugin:
   ```bash
   cargo xtask bundle one_pole_plugin --release
   ```

2. Copy the generated VST3/CLAP to your system's plugin folder so your DAW can detect it


## Standalone Debugging

Running the plugin standalone is helpful for debugging.

1. Refer to the [NIH Plug documentation](https://nih-plug.robbertvanderhelm.nl/nih_plug/wrapper/standalone/fn.nih_export_standalone.html) to enable standalone mode (already done in this repo).

2. Build the standalone:
   ```bash
   cargo build
   ```

3. Run the standalone:
   ```bash
   ./target/debug/one_pole_filter
   ```

   **Note for macOS:** You might see an error like:
   ```
   Received 558 samples, while the configured buffer size is 512
   ```
   This is usually due to a sample rate mismatch as stated in this [issue](https://github.com/robbert-vdh/nih-plug/issues/147). You can fix it by running:
   ```bash
   ./target/debug/one_pole_filter -r 44100
   ```

4. For additional options, run:
   ```bash
   ./target/debug/one_pole_filter --help
   ```