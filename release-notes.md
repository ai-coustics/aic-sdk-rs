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
