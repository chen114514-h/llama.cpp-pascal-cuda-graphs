# llama.cpp — CUDA Graphs for Pascal (sm_61)
**No build tools? Download the prebuilt Windows x64 binary:** [Releases v1.1.0-sm61](https://github.com/chen114514-h/llama.cpp-pascal-cuda-graphs/releases/latest)


> **Maintained by CYL** — high school student, tinkering with CUDA and local LLMs.

A small fork of [llama.cpp](https://github.com/ggml-org/llama.cpp) that lowers the CUDA Graphs compute-capability gate from Volta (7.0) to DP4A (6.1), unlocking CUDA Graphs on Pascal GPUs such as the **GTX 1080 / GTX 1070 / GTX 1060**.

## Why this fork exists

Upstream `llama.cpp` only enables CUDA Graphs on GPUs with compute capability ≥ 7.0 (Volta). Pascal cards (`sm_61`) are deliberately excluded from that code path, even though the required primitives are available on the hardware.

This fork changes a single condition so Pascal GPUs can use CUDA Graphs too.

## The change

In `ggml/src/ggml-cuda/ggml-cuda.cu`, the architecture gate inside `ggml_cuda_graph_set_enabled()` is lowered:

```cpp
-    if (ggml_cuda_info().devices[cuda_ctx->device].cc < GGML_CUDA_CC_VOLTA) {
+    if (ggml_cuda_info().devices[cuda_ctx->device].cc < GGML_CUDA_CC_DP4A) {
```

`GGML_CUDA_CC_VOLTA` is `700` and `GGML_CUDA_CC_DP4A` is `610`. Pascal reports `cc == 610`, so it now passes the gate and CUDA Graphs are enabled.

## Origin

This is the change from llama.cpp [PR #27721](https://github.com/ggml-org/llama.cpp/pull/27721) by **@ArtyomITA** ("CUDA: enable CUDA graphs on Pascal (sm_61)"), rebased onto a November 2026 snapshot of `llama.cpp` master.

## Benchmarks

Reported by the PR author (GTX 1080, CUDA 12.4):

- MoE decode: **41.2 → 57.6 tok/s** (+39.8%)

Measured with a Windows build of this fork (GTX 1080 8 GB + Ryzen 7500F + 32 GB DDR5):

### Qwen3.6-35B-A3B

| Quant | Configuration | Decode |
|---|---|---|
| UD-IQ4_XS | 16K ctx, q4_0 KV, `n-cpu-moe=30`, `load-mode=none`, no MTP | **24.3 tok/s** (959-token prompt); **22.1 tok/s** (9,757-token prompt) |
| UD-IQ4_XS-MTP | 24K ctx, q4_0 KV, `n-cpu-moe=32`, `load-mode=none`, `draft-mtp` | **28.2 tok/s** (MTP draft acceptance 66.7%) |
| UD-IQ4_XS-MTP | 24K ctx, q4_0 KV, `n-cpu-moe=36`, `load-mode=none`, `draft-mtp`, vision encoder attached | **28.1 tok/s** at ~23.7K-token context (7,407 MiB VRAM) |
| Q3_K_M | newer llama.cpp CPU-offload path | 0.3 → 5.5 tok/s (CUDA Graphs itself ~+3.5%) |

> Build: measured on the 2026-11-22 build (llama.cpp 1.0.0-dev), matching `v1.0.0-sm61`.

### Qwen4-35B-A3B (UD-IQ4_XS)

| Configuration | Decode |
|---|---|
| 128K ctx, q8_0 KV, `n-cpu-moe=38`, MTP 2, real agent session | **33.4 tok/s** (1,234-token output); **22.4 tok/s** (19,253-token output) |
| 64K ctx, q4_0 KV, `n-cpu-moe=38`, MTP 2, 128-token bench | **25.4 tok/s** (median of 3 runs) |

> Build: measured on the 2026-12-20 build (llama.cpp 1.2.0-dev), shipped in `v1.1.0-sm61`.

### Qwen3.5-9B (Q4_K_M)

| Configuration | Decode |
|---|---|
| CUDA Graphs ON vs OFF | 31.2 vs 29.7 tok/s (**+5%**) |

> Build: measured on the 2026-11-22 build (llama.cpp 1.0.0-dev), matching `v1.0.0-sm61`.

> Qwen3.6 IQ4_XS and Qwen4 rows report absolute throughput with CUDA Graphs enabled; ON/OFF A/B comparisons were not run for those models. Qwen3.6 IQ4_XS requires `load-mode=none` — with the default `mmap`, decode dropped to ~5.5 tok/s. Results vary with model, quantization, and offload settings. The largest win is on MoE decode.

## Runtime switch

Set `GGML_CUDA_DISABLE_GRAPHS=1` to disable CUDA Graphs at runtime without rebuilding:

```powershell
$env:GGML_CUDA_DISABLE_GRAPHS = "1"
```

## Building on Windows

Requirements:

- NVIDIA CUDA Toolkit 12.x
- Visual Studio 2022 Build Tools (MSVC)
- CMake ≥ 3.14

```powershell
cmake -B build -DGGML_CUDA=ON -DCMAKE_VS_PLATFORM_TOOLSET_CUDA=12.6
cmake --build build --config Release
```

Notes for common Windows build issues:

- If you hit a missing `nvml.h`, install the `nvml_dev` CUDA component.
- If MSBuild cannot locate CUDA, copy the `BuildCustomizations` files (`.props` / `.targets` / `.xml`) from the CUDA Toolkit into the VS Build Tools `BuildCustomizations` directory, and pass `-DCMAKE_VS_PLATFORM_TOOLSET_CUDA=<version>`.
- A corrupted `.obj` (LNK1136) is usually resolved by deleting the ggml-cuda object files and rebuilding.

## Usage

Run `llama-server` as usual; it is fully compatible with upstream `llama.cpp` flags:

```powershell
llama-server.exe -m model.gguf -ngl 999 --port 8080
```

## Prebuilt Windows binaries

The compiled `llama-server.exe` (plus the required DLLs and CUDA runtime libraries) can be distributed alongside the source. See the repository releases for a ready-to-run Windows package.

## License

MIT, same as llama.cpp. See the upstream project for full documentation: <https://github.com/ggml-org/llama.cpp>
