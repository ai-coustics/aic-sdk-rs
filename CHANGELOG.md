# Changelog

## 0.27.0

### Breaking Changes

#### Processor renamed to enhancer

Every type named "processor" is now named "enhancer", `ProcessorConfig` is now `AudioConfig`,
and `AicError` is now `Error`.
Methods and behavior are unchanged. The old names are no longer available.

##### What changed

| Before (0.26.0) | Now |
| --- | --- |
| `Processor` | `Enhancer` |
| `ProcessorContext` | `EnhancerContext` |
| `ProcessorParameter` | `EnhancerParameter` |
| `ProcessorConfig` | `AudioConfig` |
| `AicError` | `Error` |
| `ProcessorAsync`, `VadAsync` | Removed, see below |

##### Before

```rust
use aic_sdk::{Processor, ProcessorConfig, ProcessorParameter};

let config = ProcessorConfig::optimal(&model);
let mut processor = Processor::new(&model, &license_key)?.with_config(&config)?;
processor
    .context()
    .set_parameter(ProcessorParameter::EnhancementLevel, 0.8)?;
processor.process(&mut audio_block)?;
```

##### After

```rust
use aic_sdk::{AudioConfig, Enhancer, EnhancerParameter};

let config = AudioConfig::optimal(&model);
let mut enhancer = Enhancer::new(&model, &license_key)?.with_config(&config)?;
enhancer
    .context()
    .set_parameter(EnhancerParameter::EnhancementLevel, 0.8)?;
enhancer.process(&mut audio_block)?;
```

#### Async wrappers removed

`ProcessorAsync` and `VadAsync` have been removed, and with them the `async` feature.
They were thin wrappers over a thread pool, which the SDK kept control over. Instead of
providing APIs for better threading control, users should now offload processing to their
own thread pool, using the synchronous `Enhancer` and `Vad`, respectively.

#### New error variants

`Error` has new variants, so exhaustive `match` expressions on it need new arms.
`Error::InvalidOperation` can also be returned by the stable API; the others are only returned
by the experimental API:

- `Error::InvalidOperation`
- `Error::NotReady`
- `Error::TooManyStreams`
- `Error::BackendUnsupported`
- `Error::DeviceUnavailable`
- `Error::DeviceOutOfMemory`

### New Features

The following APIs are experimental. They live in `aic_sdk::experimental` and may change or be removed.

- `BatchEnhancer` and `BatchEnhancerStream` batch audio from multiple streams through a shared
  enhancement model. `Backend::Cpu` runs the model on the CPU. `Backend::Cuda` runs it on an NVIDIA
  GPU and is available on glibc-based Linux only; elsewhere `BatchEnhancer::new` fails with
  `Error::BackendUnsupported`. The CUDA driver, cuBLAS and cuDNN are loaded at runtime and need
  CUDA 13.0 or newer (driver R580+). `BatchEnhancerStream::process` blocks until the model has run
  on the block; `BatchEnhancerStream::process_async` awaits it instead.
- `HandoverDetector` predicts conversational turn handovers from streaming audio.

### Improvements

- `Enhancer::energy_vad_context` takes `&self` instead of `&mut self`, like `Enhancer::context`.
- Creating and dropping context handles no longer allocates, so contexts can be created on audio
  processing threads, for example to read a VAD result right after processing a block.

### Bug Fixes

- Fixed a race where `Analyzer::reset` could be missed if the paired `Collector` was still
  handling a previous reset.

## 0.26.0 - 2026-11-05

### Breaking Changes

#### New model file version

This release requires model file version 8.
Re-download your models so the SDK does not reject them with `AicError::ModelVersionUnsupported`.
See the [compatibility matrix](https://docs.ai-coustics.com/reference/sdk/compatibility-matrix).

### New Features

- Quail Voice Focus 2.2 has been replaced by version 2.3, with model key `quail-vf-2.3-l-16khz` and `quail-vf-2.3-s-16khz`.
  Quail Voice Focus 2.2 (`quail-vf-2.2-l-16khz`/`quail-vf-2.2-s-16khz`) is not loadable by this SDK version any more.

- VAD Voice Focus 2.0 has been replaced by version 2.1, with model key `vad-vf-2.1-s-16khz`.
  VAD Voice Focus 2.0 (`vad-vf-2.0-s-16khz`) is not loadable by this SDK version any more.

- Tyto 1.1 has been replaced by version 1.2, with key `tyto-1.2-l-16khz`.
  Tyto 1.1 (`tyto-1.1-l-16khz`) is not loadable by this SDK version any more.

### Improvements

- The SDK now supports loading models with half-precision parameters (`f16`),
  improving inference speed on memory-bound models without sacrificing model performance.
- `aic-sdk-sys` now includes pre-generated bindings for all supported SDK targets. Building the Rust SDK no longer requires libclang, including when cross-compiling.

## 0.25.2 - 2026-10-26

### Bug Fixes

- Updated internal dependencies to address the recently disclosed eMudhra certificate vulnerability.

## 0.25.1 - 2026-10-07

### Improvements

- Improved the robustness of the `interfering_speech` dimension in Tyto 1.1.

### Bug Fixes

- Fixed a click and brief drop in audio volume with Quail Voice Focus models when speech is first detected after processing starts or the processor is reset.
- Quail Voice Focus models now apply the requested enhancement level (`ProcessorParameter::EnhancementLevel`) even before speech is first detected. Previously, all nonzero enhancement levels produced the same audio during this initial period.
- Fixed `terminate_session` blocking until sessions created after the call ended. Terminating the last session now waits only for the final usage reports of sessions that were already terminated. With `ProcessorAsync` and `VadAsync`, these blocked calls could occupy every thread of the shared processing pool and stall all processing indefinitely.

## 0.25.0 - 2026-09-29

### Breaking Changes

- Removed unnecessary `Result` returns from methods whose native errors are prevented by the Rust bindings:
  - `ProcessorContext::parameter`, `VadContext::parameter`, and `EnergyVadContext::parameter` now return `f32` directly.
  - `ProcessorContext::reset`, `VadContext::reset`, `EnergyVadContext::reset`, and `Analyzer::reset` now return `()`.
  - `Processor::terminate_session`, `Vad::terminate_session`, and `Analyzer::terminate_session` now return `()`; the async methods on `ProcessorAsync` and `VadAsync` also return `()` when awaited.

### New Features

- Added `EnergyVadContext`, created through `Processor::energy_vad_context` or `ProcessorAsync::energy_vad_context`, for energy-based voice activity
detection using enhancement output. This is the same energy-based VAD available in pre-0.22 SDK versions. It behaves differently from the previous version.
It now picks up quiet and distant speech much more reliably, so you'll miss fewer words on speakerphones and in far-field setups.
It also triggers more often on background noise and background voices. If you see too many false activations, lower the sensitivity parameter (default 6.0).
A value around 4.0 gives a false-activation rate close to the previous version while still detecting more distant speech.

### Improvements

- Added new SIMD-enabled operations in AirTen, yielding better inference performance.
- SDK-internal error reports now include more detail on why a backend request failed.

### Bug Fixes

- Fixed `experimental.audio.output_clipping_samples` to count clipping in the final mixed output.

### Platform Support

- Added the Linux musl release targets `x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl`. The published `libaic.a` supports the default static linking only; the `dynamic-linking` and `runtime-linking` features have no musl `libaic.so` to bind against.

## 0.24.0 - 2026-09-07

### New Features

#### SDK-internal error reporting

The SDK reports its own backend failures to ai-coustics error tracking. Covered are failed session
activations, failed usage reports, and bearer token refreshes rejected by
`Processor::update_bearer_token`, `Vad::update_bearer_token` and `Analyzer::update_bearer_token`.

A report contains the error class and message, the SDK version and wrapper, the model ID, the
operating system, the CPU architecture, and the account the license was issued to. It contains no
audio, no license key and no bearer token.

Disable reporting with `DO_NOT_TRACK=1`. The variable is read once per process. Licenses with an
offline entitlement and `wasm32` builds never report.

## 0.23.1 - 2026-09-07

### New Features

#### Model downloads reuse the manifest

`Model::download` no longer fetches the artifact manifest on every call.
A cached manifest is now stored next to the models `.manifest-cache.json` and serves every model until the validity window returned by the artifact server expires.

Manifest requests now give up after 30 seconds. They previously had no timeout and could hang for
as long as the operating system kept retrying the connection.

## 0.23.0 - 2026-08-10

### Breaking Changes

#### New model file version

This release requires model file version 7. Re-download your models so the SDK does not reject them
with `AicError::ModelVersionUnsupported`. See the
[compatibility matrix](https://docs.ai-coustics.com/reference/sdk/compatibility-matrix).

### New Features

#### Tyto 1.0 has been replaced by Tyto 1.1

The analysis model is now Tyto 1.1, `tyto-1.1-l-16khz`. Tyto 1.0 (`tyto-l-16khz`) is not loadable by
this SDK version any more.

#### Analysis result fields changed

`AnalysisResult` gained a field and lost one:

- Added: `codec_degradation`, a measure of artifacts introduced by lossy speech codecs, e.g. from a
  low bitrate or a narrowband codec.
- Removed: `media_speech`.

### Bug Fixes

- `Analyzer::analyze_buffered` no longer crashes when OpenTelemetry reporting is enabled.

## 0.22.0

This release contains two breaking changes that affect every integration:

- **All audio APIs are mono only.** The multi-channel process/buffer methods are gone.
- **The VAD is its own type.** Voice activity detection runs on dedicated VAD models through `Vad`
  (and `VadAsync`), and can no longer be derived from a processor.

Both migrations are covered step by step below.

### Breaking Changes

#### Multi-channel support removed

The processor and the analyzer's collector now operate on mono audio only.

All models process mono inputs. Previously the processor mixed all input channels down to mono
internally, which could lead to surprising results. To prevent misunderstandings, all APIs now take
exclusively mono inputs.

To process multi-channel audio, downmix to mono before calling `Processor::process`, or create a
separate processor instance per channel.

- `Processor::process_planar`, `process_interleaved` and `process_sequential` are replaced by a
  single `Processor::process` that takes a plain mono `&mut [f32]`. The same applies to
  `ProcessorAsync::process` and to `Collector::buffer_planar`, `buffer_interleaved` and
  `buffer_sequential`, which are replaced by `Collector::buffer`.
- `ProcessorConfig::num_channels` and `ProcessorConfig::with_num_channels` are removed. The layout
  choice and channel count added surface area without adding capability, since processing always
  mixed every channel down to mono internally.
- Frame terminology is replaced by block-size terminology throughout, matching the mono C API. With
  mono audio a frame is a single sample, so "number of frames" and "block size" describe the same
  value:
  - `ProcessorConfig::num_frames` is now `ProcessorConfig::block_size`.
  - `ProcessorConfig::allow_variable_frames` is now `ProcessorConfig::variable_block_size`, and
    `with_allow_variable_frames` is now `with_variable_block_size`.
  - `Model::optimal_num_frames` is now `Model::optimal_block_size`.
- The OpenTelemetry `audio.channels` metric has been kept for backwards compatibility, but it now
  always reports exactly one channel.

Before:

```rust,ignore
// Stereo in, stereo out. The SDK mixed both channels down to mono internally.
let config = ProcessorConfig::optimal(&model).with_num_channels(2);
let mut processor = Processor::new(&model, &license_key)?.with_config(&config)?;

let mut left = vec![0.0f32; config.num_frames];
let mut right = vec![0.0f32; config.num_frames];
processor.process_planar(&mut [&mut left, &mut right])?;
```

After:

```rust,ignore
let config = ProcessorConfig::optimal(&model);
let mut processor = Processor::new(&model, &license_key)?.with_config(&config)?;

// Downmix to mono yourself, then process a single buffer in place.
let mut mono: Vec<f32> = left
    .iter()
    .zip(&right)
    .map(|(l, r)| 0.5 * (l + r))
    .collect();

processor.process(&mut mono)?;
```

If you need per-channel output instead of a downmix, create one processor per channel and call
`Processor::process` once per channel with that channel's buffer.

The same applies to the analyzer: downmix multi-channel audio before calling `Collector::buffer`, or
create a separate collector/analyzer pair per channel.

#### VAD moved into its own type, energy-based VAD removed

Voice activity detection is no longer a side effect of enhancement. It is now a first-class type,
`Vad` (plus `VadAsync` with the `async` feature), that runs a dedicated VAD model such as
`vad-2.1-xxs-16khz`.

Energy-based VADs, which inferred speech activity from the output level of an enhancement model,
have been removed. They were an approximation and their accuracy depended on the enhancement model
in use. A dedicated VAD model is trained for the task and is considerably more accurate.

- `Processor::vad_context` and `ProcessorAsync::vad_context` are removed. Create a `Vad` (or
  `VadAsync`) from a VAD model and read its prediction through `Vad::context` instead.
- A `Processor` accepts only enhancement and bypass models, and a `Vad` accepts only VAD models.
  Every other model type is rejected with `AicError::ModelTypeUnsupported`.
- The VAD advances on `Vad::process` instead of whenever the processor processed audio.
- The `VadParameter::Sensitivity` range is now always 0.0 to 1.0, the probability threshold of the
  VAD model output. The 1.0 to 15.0 energy-threshold range of the removed energy-based VAD is gone.
- `ProcessorContext::reset` no longer resets any VAD state. Use `VadContext::reset` for the VAD.
- `Processor::processor_context`, `ProcessorAsync::processor_context`, `Vad::vad_context` and
  `VadAsync::vad_context` are renamed to `context`.

Before:

```rust,ignore
// One model, one processor: enhancement and VAD were coupled.
let mut processor = Processor::new(&model, &license_key)?.with_config(&config)?;

let vad_ctx = processor.vad_context();
vad_ctx.set_parameter(VadParameter::Sensitivity, 5.0)?; // energy threshold

// The VAD updated as a side effect of enhancement.
processor.process_interleaved(&mut audio)?;

println!("Speech detected: {}", vad_ctx.is_speech_detected());
```

After:

```rust,ignore
// Load a dedicated VAD model and create a `Vad` from it.
let vad_model = Model::from_file("path/to/vad_model.aicmodel")?;
let vad_config = ProcessorConfig::optimal(&vad_model);

// Returns `AicError::ModelTypeUnsupported` if the model is not a VAD model.
let mut vad = Vad::new(&vad_model, &license_key)?.with_config(&vad_config)?;

let vad_ctx = vad.context();
vad_ctx.set_parameter(VadParameter::Sensitivity, 0.8)?; // probability

// The VAD is driven explicitly and does not modify the audio.
vad.process(&audio)?;

println!("Speech detected: {}", vad_ctx.is_speech_detected());
```

##### Run the VAD on the original audio

If you use enhancement and VAD together, **feed the VAD the original input audio, not the
processor's enhanced output.** Run the two side by side on the same mono block rather than chaining
them:

```rust,ignore
// Recommended: both see the same original input block.
vad.process(&audio)?;            // reads the block, does not modify it
processor.process(&mut audio)?;  // enhances the block in place
```

`Vad::process` takes an immutable slice and leaves the buffer untouched, so calling it on the same
buffer before `Processor::process` is all it takes to keep the VAD on the unprocessed signal.

Enhancement is designed to change the signal, so running the VAD on its output means detecting
speech in audio that no longer matches what the VAD model expects. It also stacks the processor's
delay on top of the VAD's own prediction delay, which makes speech decisions harder to align.

##### Delay queries renamed

There is no single "output delay" any more. The processor delays audio, the VAD does not, so the two
queries are now named after what they actually report:

- `ProcessorContext::output_delay` is now `ProcessorContext::audio_delay`. It is an **audio** delay:
  the enhanced samples leave `Processor::process` that many samples behind their input.
- `VadContext::prediction_delay` replaces the processor-driven delay query for the VAD. It is a
  **prediction** delay and is *not* applied to the audio, since `Vad::process` leaves the buffer
  untouched. It tells you how far behind its own input the published prediction is, so you can line
  speech decisions up with the audio timeline.

With both fed from the same input block, the two delays are independent of each other:

```rust,ignore
let audio_delay = proc_ctx.audio_delay();
let prediction_delay = vad_ctx.prediction_delay();

// The enhanced audio lags the input by `audio_delay`.
// The VAD prediction lags the same input by `prediction_delay`.
```

`Vad` mirrors the processor's lifecycle and control surface:

- `Vad::new`, `Vad::with_otel_config`, `Vad::initialize`, `Vad::with_config`, `Vad::process` and
  `Vad::terminate_session`
- `Vad::context` for thread-safe control handles
- `VadContext::reset`, `VadContext::prediction_delay`, `VadContext::update_bearer_token`
- `VadContext::is_speech_detected`, `VadContext::raw_vad_probability`, `VadContext::set_parameter`,
  `VadContext::parameter`

See `examples/vad.rs` for a complete example.

#### Renamed error variants

Some error variants are no longer processor-specific, since they are now also returned by the VAD:

- `AicError::ProcessorNotInitialized` is now `AicError::NotInitialized`, since processors, VADs and
  collectors all report it.
- `AicError::EnhancementNotAllowed` is now `AicError::ProcessingNotAllowed`.
- `AicError::ModelFilePathInvalid` is now `AicError::FilePathInvalid`.

The numeric values of the underlying error codes are unchanged, so only source-level references need
updating.

### New Features

- Added `Processor::terminate_session`, `ProcessorAsync::terminate_session`,
  `Vad::terminate_session`, `VadAsync::terminate_session` and `Analyzer::terminate_session` to end a
  telemetry session on demand instead of waiting for the processor, VAD or analyzer to be dropped.
  This is useful in integrations where object deallocation may be delayed. After termination the
  processor and VAD may no longer process audio and the analyzer may no longer analyze buffered
  audio.

  ```rust,ignore
  // Ends the telemetry session without waiting for the drop.
  processor.terminate_session()?;
  ```

### Bug Fixes

- Resetting the VAD state through `VadContext::reset` now immediately clears the published speech
  detection and raw VAD probability values, so `is_speech_detected` and `raw_vad_probability` no
  longer return stale values from the previous stream after a reset.

## 0.21.4 - 2026-07-08

### Platform Support

- The SDK can now be built with any Rust version, including the same version the native library was built with.
- Enabled static linking for Android.

## 0.21.3 - 2026-07-03

## Platform Support

- Windows MSVC: the shipped `aic.dll` (x86_64 and arm64) now statically links the MSVC C runtime, so it no longer requires the Visual C++ Redistributable to be installed.
- Windows MSVC: both CRT variants of the static import library are now shipped, `lib/dynamic-crt/aic.lib` and `lib/static-crt/aic.lib`. This lets consumers match their own runtime setting and avoids LNK2038 mismatches for projects building with the default `/MD`, which a `/MT`-only library would break.
- Apple: the release artifacts now include an `aic-sdk-apple-xcframework` bundle covering macOS, Mac Catalyst, iOS, tvOS, and visionOS (device and simulator).

## 0.21.2 - 2026-06-30

### Platform Support

- Added Windows GNU/LLVM release targets `x86_64-pc-windows-gnullvm` and `aarch64-pc-windows-gnullvm`

## 0.21.1 - 2026-06-26

### New Features

Support for offline entitlements in JWT licenses.

## 0.21.0 - 2026-06-22

### New Features

This release includes a new `VadContext::raw_vad_probability` API to read the raw output of a VAD model.

### Changes

Reduced the necessary output delay of the `Processor` when using `allow_variable_frames = true`.

## 0.20.0 - 2026-06-11

### New Features

This release includes several new APIs for running our newest audio intelligence model, _Tyto_.

The new APIs introduce two new concepts: The `Collector` and the `Analyzer`.

- The `Collector` is designed to be placed in the audio thread, buffering audio chunks for later analysis.
- The `Analyzer` is designed to be run separately. Analysis models are computationally expensive and cannot run in the audio thread. The analyzer has access to the audio buffered by the collector, and it can access it safely across threads.

Initialize the `Collector` with the same configuration as your existing `Processor` and you can
call the `Collector::buffer_*` APIs in the same manner as the `Processor::process_*` APIs.

Call `Analyzer::analyze_buffered` in a separate thread to obtain an analysis of the latest audio buffered by the `Collector`.

## 0.19.3 - 2026-06-09

### Platform Support

- Fixed a crash on Android during startup

## 0.19.2 - 2026-06-05

### New Features

- Added two opt-in linking modes for the native AIC SDK, in addition to the default static linking. They are mutually exclusive; enabling both selects `runtime-linking`.

  - `dynamic-linking` links a shared `libaic` (`libaic.so` / `libaic.dylib` / `aic.dll`) at build time.
  - `runtime-linking` loads `libaic` lazily on first use through the OS dynamic loader, with no build-time link step.

  Unlike the default static linking, both modes are unaffected by the Rust `1.97.0-beta.1` link issue. See the "Linking the native SDK" section in the README for how to make the library discoverable at run time.

- Added `load_library` and `is_library_loaded` (with the `runtime-linking` feature) to load a specific `libaic` file before the first SDK call instead of relying on the platform default name, plus the `DynamicLoadingError` type returned on failure.

  ```rust,ignore
  // Optional: pick an exact file before the first SDK call.
  unsafe { aic_sdk::load_library("/path/to/libaic.so")?; }
  ```

## 0.19.0 - 2026-05-27

### New Features

- Added JWT bearer token refresh via `ProcessorContext::update_bearer_token`. When the processor was created with a JWT license, this swaps in a renewed token while audio processing continues uninterrupted.

  ```rust,no_run
  use aic_sdk::{Model, Processor};

  let model = Model::from_file("/path/to/model.aicmodel")?;
  let processor = Processor::new(&model, "<jwt-license>")?;
  let processor_context = processor.processor_context();
  processor_context.update_bearer_token("<renewed-jwt>")?;
  ```

- Added `AicError::TokenUpdateUnsupported`, returned by `ProcessorContext::update_bearer_token` when either the originally configured key or the new token is not a JWT. The existing token stays in use in that case.

- `VadParameter::Sensitivity` is now also supported on dedicated VAD models (e.g. Quail VAD), where the value is interpreted as the speech probability threshold in the range `0.0` to `1.0`. Energy-based VADs continue to use the existing `1.0` to `15.0` range. The default is now model-specific.

- Added `OtelConfig::export_interval_ms` to control how often OpenTelemetry metrics are exported. Set to `0` to keep the SDK default of 60 000 ms.

  ```rust,no_run
  use aic_sdk::{Model, OtelConfig, Processor};

  let model = Model::from_file("/path/to/model.aicmodel")?;
  let otel = OtelConfig {
      export_interval_ms: 5_000,
      ..OtelConfig::enabled()
  };
  let processor = Processor::with_otel_config(&model, "license", &otel)?;
  ```

### Breaking Changes

- Compatible model file version was bumped to 4. Models built for earlier versions are no longer supported.

## 0.18.0 - 2026-05-27

### New Features

- Added `ProcessorAsync`, an async wrapper around `Processor` that offloads processing to a background thread pool, gated behind the new `async` feature. The implementation is runtime-agnostic and works on any executor (tokio, smol, async-std, ...).

  ```toml
  [dependencies]
  aic-sdk = { version = "0.18", features = ["async"] }
  ```

  ```rust,no_run
  use aic_sdk::{Model, ProcessorAsync, ProcessorConfig};

  #[tokio::main]
  async fn main() -> Result<(), aic_sdk::AicError> {
      let model = Model::from_file("/path/to/model.aicmodel")?;
      let config = ProcessorConfig::optimal(&model).with_num_channels(2);
      let processor = ProcessorAsync::new(&model, "license")?
          .with_config(&config)
          .await?;

      let audio = vec![0.0f32; config.num_channels as usize * config.num_frames];
      let audio = processor.process_interleaved(audio).await?;
      Ok(())
  }
  ```

- Added `OtelConfig` and explicit OpenTelemetry constructors via `Processor::with_otel_config` / `ProcessorAsync::with_otel_config`. These override `AIC_SDK_OTEL_ENABLE` for a single processor.

  ```rust,no_run
  use aic_sdk::{Model, OtelConfig, Processor, ProcessorConfig};

  let model = Model::from_file("/path/to/model.aicmodel")?;
  let otel = OtelConfig::with_session_id("session-1");
  let config = ProcessorConfig::optimal(&model);

  let processor = Processor::with_otel_config(&model, "license", &otel)?
      .with_config(&config)?;
  ```

## 0.17.1 - 2026-05-06

### Improvements

- Increased maximum VAD speech hold duration from 100x to 300x the model's window size.

### Bug Fixes

- Removed zero-padding when the host frame size does not match the model frame size, which caused unexpected behavior for some models.

## 0.17.0 - 2026-04-23

### New Features

- Added support for Quail Voice Focus 2.1 models.

### Breaking Changes

- Quail Voice Focus 2.0 is no longer supported.
- Compatible model file version was bumped to 3.

## 0.16.0 - 2026-04-16

### New Features

- This release adds an **experimental** feature to export real-time audio processing metrics via OpenTelemetry (OTel).
  The new feature is currently disabled by default and available for testing on early access only.

## 0.15.1 - 2026-03-17

### Improvements

- Improved performance of telemetry when using multiple processors.

## Fixes

- The scaling factor of the STFT now changes depending on the sample rate.

## 0.15.0 - 2026-02-27

### New features

- Support for V2 model files, which includes support for the new Quail Voice Focus 2.0 model.

### Improvements

- The parameters of Quail models are no longer fixed. The enhancement level of every model can now be adjusted between 0.0 and 1.0
- setting `AIC_LIB_PATH` at compile-time will now overwrite the downloaded library when the feature `download-lib` is active

### Breaking Changes

- V1 model files are no longer supported.
- The error `AicError::ParameterFixed` was removed
- The parameter `ProcessorParameter::VoiceGain` was removed
- The parameter `VadParameter::SpeechHoldDuration` previously held detected speech for half of the specified duration. It has now been changed to better represent the intention of the developer.
- The default value for `VadParameter::SpeechHoldDuration` was changed from 50 ms to 30 ms to match the existing behavior.

### Fixes

- `VadContext::set_parameter` no longer returns an error when trying to set a valid speech hold duration value before calling `Processor::initialize`.

## 0.14.0 - 2026-01-23

### Improvements

- Increased the maximum speech hold duration of the VAD from 20 to 100x the model's window size.

### Fixes

- Fixed an issue causing the VAD's state to be reset on every `Processor::process_*` call.

### Breaking changes

- `AicError::ModelNotInitialized` has been renamed to `AicError::ProcessorNotInitialized`.

## 0.13.1 - 2026-01-15

### Fixes

- Fixed an issue allowing users to change processor parameters with certain models

## 0.13.0 - 2026-01-14

This release integrates ai-coustics C library version 0.13.0, which comes with a number of new features and several breaking changes.

Most notably, the C library no longer includes any models, which significantly reduces the library's binary size. The models are now available separately for download at <https://artifacts.ai-coustics.io>.

**New license keys required**: License keys previously generated in the [developer portal](https://developers.ai-coustics.io) will no longer work. New license keys must be generated.

**Model naming changes**: Quail-STT models are now called "Quail" - These models are optimized for human-to-machine enhancement (e.g., Speech-to-Text (STT) applications). Quail models are now called "Sparrow" - These models are optimized for human-to-human enhancement (e.g., voice calls, conferencing). This naming change clarifies the distinction between STT-focused models and human-to-human communication model

**Major architectural change**: The API has been restructured to separate model data from processing instances. What was previously called `Model` (which handled both model data and processing) has been split into:

- `Model`: Now represents only the ML model data loaded from files or memory
- `Processor`: New type that performs the actual audio processing using a model
- Multiple processors can share the same model, allowing efficient resource usage across streams
- To change parameters, reset the processor and get the output delay, a processor context must now be created via `Processor::processor_context`. This context can be freely moved between threads

### New features

- Models now load from files via `Model::from_file()`.
- Models can also be created from in-memory buffers with `Model::from_buffer()`.
- Added `include_model!` macro that embeds model binaries at compile time with guaranteed 64-byte alignment.
- Added `Model::id()` to query the identifier of a loaded model.
- A single `Model` can be shared across multiple `Processor` instances (wrap in `Arc` for shared ownership).
- Added `Processor::new()` to create processors from a model, each with independent state while sharing model weights.
- Added `get_compatible_model_version()` to query the required model version for this SDK.
- Added optional `download-model` feature with `Model::download()` helper to fetch models from the ai-coustics artifact repository with manifest lookup, checksum verification, and compatibility checks.
- Added `ProcessorConfig::optimal()` helper that returns a configuration pre-filled with the model's optimal sample rate and frame count.
- Added builder methods `ProcessorConfig::with_num_channels()` and `ProcessorConfig::with_allow_variable_frames()`.
- Model query methods are now on `Model`:
  - `Model::optimal_sample_rate()` - gets optimal sample rate for a model
  - `Model::optimal_num_frames()` - gets optimal frame count for a model at given sample rate
- Added new error variants for model loading:
  - `AicError::ModelInvalid`
  - `AicError::ModelVersionUnsupported`
  - `AicError::ModelFilePathInvalid`
  - `AicError::FileSystemError`
  - `AicError::ModelDataUnaligned`
  - `AicError::ModelDownload`

### Breaking changes

- **Separated model loading from audio processing**: `Model` now only loads `.aicmodel` assets from disk or memory, while processing moved to a new `Processor` created from a borrowed `Model`.
- Removed `ModelType` enum; callers must supply a model file instead of selecting a built-in model.
- Removed `Model::new()`, `Model::initialize()`, and `Model::process_*()` methods.
- `Processor::initialize()` now takes a `ProcessorConfig` struct instead of discrete arguments.
- `EnhancementParameter` was renamed to `ProcessorParameter`:
  - `EnhancementParameter::Bypass` → `ProcessorParameter::Bypass`
  - `EnhancementParameter::EnhancementLevel` → `ProcessorParameter::EnhancementLevel`
  - `EnhancementParameter::VoiceGain` → `ProcessorParameter::VoiceGain`
- Parameter and control methods moved to `ProcessorContext` (obtained via `Processor::processor_context()`):
  - `Model::reset()` → `ProcessorContext::reset()`
  - `Model::parameter()` → `ProcessorContext::parameter()`
  - `Model::set_parameter()` → `ProcessorContext::set_parameter()`
  - `Model::output_delay()` → `ProcessorContext::output_delay()`
- `set_parameter()` and `reset()` now take `&self` instead of `&mut self` (thread-safe).
- `output_delay()` now returns `usize` directly instead of `Result`.
- VAD construction moved from `Model::create_vad()` to `Processor::vad_context()` and now only needs `&self`.
- `AicError` gained new variants; exhaustive matches must handle them.

### Fixes

- Improved thread safety throughout the SDK.
- Fixed an issue where the allocated size for an FFT operation could be incorrect, leading to a crash.
- Corrected VAD creation for the new processor API, preventing misuse when reusing a model across processors.
- `process_planar()` now rejects channel counts above the 16-channel maximum instead of panicking.

## 0.12.0 - 2025-12-12

### New features

- Added new VAD parameter `VadParameter::MinimumSpeechDuration` used to control for how long speech needs to be present
  in the audio signal before the VAD considers it speech.

### Breaking changes

- Replaced VAD parameter `VadParameter::LookbackBufferSize` with `VadParameter::SpeechHoldDuration`, used to control
  for how long the VAD continues to detect speech after the audio signal no longer contains speech.

## 0.11.0 - 2025-12-11

### New features

- Added new Quail Voice Focus STT model (`ModelType::QuailVfSttL16`), purpose-built to isolate and elevate the foreground speaker while suppressing both interfering speech and background noise.
- Added new variants of the Quail STT model: `ModelType::QuailSttL8`, `ModelType::QuailSttS16`, and `ModelType::QuailSttS8`.
- Added `Model::process_sequential` for sequential channel data in a single buffer.

### Breaking changes

- The `num_channels` and `num_frames` arguments have been removed from `Model::process_interleaved`'s function signature. These arguments are now inferred from the buffer size and the `num_channels` value passed to `Model::initialize`.
- `ModelType::QuailSTT` was renamed to `ModelType::QuailSttL16`.
- `ModelType::QuailXS` was renamed to `ModelType::QuailXs`.
- `ModelType::QuailXXS` was renamed to `ModelType::QuailXxs`.
- `Processor::create_vad` now takes `&self` instead of `&mut self`.

### Fixes

- VAD now works correctly when `EnhancementParameter::EnhancementLevel` is set to 0 or `EnhancementParameter::Bypass` is enabled (previously non-functional in these cases).

## 0.10.1 - 2025-12-03

### Breaking changes

- Rust version limitation changed from stable 1.91.1 to beta 1.92

### Fixes

- Fixed build errors when building crates with a dependency on the `ring` crate.

## 0.10.0 - 2025-11-17

### Features

- **Quail STT** (`ModelType::QuailSTT`): Our newest speech enhancement model is optimized for human-to-machine interaction (e.g., voice agents, speech-to-text). This model operates at a native sample rate of 16 kHz and uses fixed enhancement parameters that cannot be changed during runtime. The model is also compatible with our VAD.

- Derived `Hash` on `EnhancementParameter`, `VadParameter` and `ModelType`.

### Breaking Changes

- `Parameter` was renamed to `EnhancementParameter`.
- Renamed `Model::get_parameter` to `Model::parameter` and `Vad::get_parameter` to `Vad::parameter` to follow Rust standards.
- Removed Parameter **NoiseGateEnable** as it is now a fixed part of our VAD.
- Added new error code **ParameterFixed** returned when attempting to modify a parameter of a model with fixed parameters.

## Fixes

- Fixed an issue where `aic_vad_is_speech_detected` always returned `true` when `AIC_VAD_PARAMETER_LOOKBACK_BUFFER_SIZE` was set to `1.0`.

## 0.9.1 - 2025-11-17

## Features

- **Internal library patching**: Static libraries are now patched internally to simplify usage from Rust, reducing integration complexity
- **Windows support**: Added `x86_64-pc-windows-msvc` and `aarch64-pc-windows-msvc` as supported target platforms

## 0.9.0 - 2025-11-06

### Features

- **Voice Activity Detection**: This release adds a new Quail-based VAD. The VAD automatically uses the output of a Quail model to calculate a voice activity prediction.

### Breaking Changes

- `handle_error()`'s visibility is now `pub(crate)`.

## 0.8.2 - 2025-11-06

### Fixes

- Fixed build error on macOS

## 0.8.1 - 2025-10-29

### Fixes

- Fixed documentation build on docs.rs

## 0.8.0 - 2025-10-28

### New features

- **Self-Service Licenses**: Starting with this release, you can use self-service licenses directly from our development portal.
- **Usage-Based Telemetry**: This release introduces a new telemetry feature that collects usage data, paving the way for future usage-based pricing models such as pay-per-minute billing.
  - **What we collect**: We collect only the processing time used and some diagnostic data
  - **Privacy**: We do not collect any information about your audio content. Your audio never leaves your device during our processing.
  - **Requirements**: Requires a constant internet connection. If the SDK cannot be activated online, enhancement will stop after 10 seconds. If telemetry data cannot be sent, enhancement will stop after 5 minutes. When enhancement is stopped an error will be returned, the audio will be bypassed and the processing delay will be still applied to ensure an uninterrupted audio stream without discontinuities.
  - **Error Handling**: When processing is bypassed because our backend cannot be reached or does not allow you to process, the process functions will return `AicError::EnhancementNotAllowed`. Make sure to handle this error in your implementation.
  - **Offline Licenses**: If you cannot provide a constant internet connection, please contact us to obtain a special offline license that does not require telemetry.

### Breaking changes

- **Variable number of frames supported**: `Model::initialize` now supports a variable number of frames per call. To enable this feature, use the new `allow_variable_frames` parameter in the initialize function. Set allow_variable_frames to true to enable variable frame processing, or false to maintain the previous fixed frame behavior. Note that enabling variable frames results in higher processing delay.
- **New bypass parameter**: A new parameter `Parameter::Bypass` has been added to control audio processing bypass while preserving algorithmic delay. When enabled, the input audio passes through unmodified, but the output is still delayed by the same amount as during normal processing. This ensures seamless transitions when toggling enhancement on/off without audible clicks or timing shifts.
- **Updated Error Codes**: Expanded and renamed error variants, with additional license-related errors.
- **Version API improved**: `aic_sdk_version()` was renamed to `aic_sdk::get_version()` and it now returns a `&'static str`.

### Fixes

- The internal model state is now automatically reset when processing is paused (e.g., when bypass is enabled or enhancement level is set to 0). This ensures a clean state when processing resumes.
- The reset operation now ensures that all internal DSP components are properly reset, providing a more thorough clean state.
- Fixed an issue where, after a successful initialization, a subsequent initialization error would not properly block processing, potentially allowing operations on a partially initialized model.
- Fixed an issue where toggling bypass mode or switching enhancement levels could produce discontinuities.

## 0.6.3 – 2025-08-22

- Integrates aic-sdk `v0.6.3`.
