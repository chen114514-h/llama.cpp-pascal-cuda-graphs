# llama.cpp — 为 Pascal (sm_61) 解锁 CUDA Graphs
**不想自己编译？** 直接下载 [Windows x64 预编译包 v1.1.0-sm61](https://github.com/chen114514-h/llama.cpp-pascal-cuda-graphs/releases/latest)，基于 CUDA 12.6，无需编译环境。


> 让 GTX 1080 / 1070 / 1060 也能用上 CUDA Graphs。上游 `llama.cpp` 只在算力 ≥ 7.0（Volta 及更新）的显卡上启用该特性，本分支把这个门槛下调到 DP4A（6.1）。

> **维护者：CYL** —— 高中生，喜欢折腾 CUDA 与本地大模型。

- 补丁规模：**1 个文件、1 行代码**
- 上游 PR 作者报告：MoE 生成 **41.2 → 57.6 tok/s（+39.8%）**
- 本机实测：Qwen4-35B-A3B UD-IQ4_XS **22.4–33.4 tok/s**；Qwen3.6-35B-A3B UD-IQ4_XS **22.1–28.2 tok/s**；Qwen3.5-9B 开关对照 **+5%**
- 许可证：MIT（与 llama.cpp 一致）

---

## 1. 为什么需要这个补丁

上游 `llama.cpp` 的 CUDA 后端在 `ggml_cuda_graph_set_enabled()` 里做了一次架构判断：只有算力 ≥ `GGML_CUDA_CC_VOLTA`（700）的设备才允许走 CUDA Graphs 路径。Pascal 架构（`sm_61`，如 GTX 1080）上报 `cc == 610`，因此被直接排除在外——尽管硬件本身完全具备所需原语。

本分支只改这一个判断条件，让 Pascal 显卡也能进入 CUDA Graphs 路径。

## 2. 具体改动

**只涉及 1 个文件、1 行代码。**

| 项目 | 内容 |
|---|---|
| 文件 | `ggml/src/ggml-cuda/ggml-cuda.cu` |
| 位置 | 第 5547 行（函数 `ggml_cuda_graph_set_enabled`） |
| 改动 | `GGML_CUDA_CC_VOLTA` → `GGML_CUDA_CC_DP4A` |

```diff
--- a/ggml/src/ggml-cuda/ggml-cuda.cu
+++ b/ggml/src/ggml-cuda/ggml-cuda.cu
@@ -5544,7 +5544,7 @@ static bool ggml_cuda_graph_set_enabled(ggml_backend_cuda_context * cuda_ctx, co
     ggml_cuda_graph * graph = cuda_ctx->cuda_graph(graph_key);
 
     if (graph->instances.empty()) {
-        if (ggml_cuda_info().devices[cuda_ctx->device].cc < GGML_CUDA_CC_VOLTA) {
+        if (ggml_cuda_info().devices[cuda_ctx->device].cc < GGML_CUDA_CC_DP4A) {
             if (!graph->disable_due_to_gpu_arch && ggml_cuda_graph_debug_enabled()) {
                 GGML_LOG_DEBUG("%s: disabling CUDA graphs due to GPU architecture\n", __func__);
             }
```

其中两个常量定义在 `ggml/src/ggml-cuda/common.cuh`：

```cpp
#define GGML_CUDA_CC_DP4A            610 // minimum compute capability for __dp4a
#define GGML_CUDA_CC_VOLTA           700
```

## 3. 涉及的文件

`ggml/src/ggml-cuda/` 目录下共有 **305 个** `.cu` / `.cuh` 文件，与本补丁相关的只有三个：

| 文件 | 作用 | 是否修改 |
|---|---|---|
| `ggml-cuda.cu` | CUDA 后端调度、CUDA Graphs 捕获与回放 | ✅ 改 1 行 |
| `common.cuh` | 定义 `GGML_CUDA_CC_VOLTA` 与 `GGML_CUDA_CC_DP4A` | ❌ 未改 |
| `graph.cuh` | `ggml_cuda_graph` 结构体、`GGML_CUDA_DISABLE_GRAPHS` 开关 | ❌ 未改 |

其余 302 个是算子内核（`mmq`、`fattn`、`rope`、`norm`、`softmax` 等），与本补丁无关。完整清单见 [`FILE-LIST.zh-CN.md`](FILE-LIST.zh-CN.md)。

## 4. 出处

改动来自 llama.cpp [PR #27721](https://github.com/ggml-org/llama.cpp/pull/27721)，作者 **@ArtyomITA**，标题“CUDA: enable CUDA graphs on Pascal (sm_61)”。本仓库将这一改动 rebase 到 2026 年 11 月的 `llama.cpp` master 快照上。

## 5. 性能数据

PR 作者报告（GTX 1080，CUDA 12.4）：

- MoE 生成：**41.2 → 57.6 tok/s（+39.8%）**

本分支在 Windows 上的实测（GTX 1080 8GB + Ryzen 7500F + 32GB DDR5）：

### Qwen3.6-35B-A3B

| 量化 | 配置 / 测试 | 结果 |
|---|---|---|
| UD-IQ4_XS | 16K ctx、q4_0 KV、`n-cpu-moe=30`、`load-mode=none`、不开 MTP | **24.3 tok/s**（959 token 输入）；**22.1 tok/s**（9,757 token 输入） |
| UD-IQ4_XS-MTP | 24K ctx、q4_0 KV、`n-cpu-moe=32`、`load-mode=none`、`draft-mtp` | **28.2 tok/s**（MTP 草稿命中率 66.7%） |
| UD-IQ4_XS-MTP | 24K ctx、q4_0 KV、`n-cpu-moe=36`、`load-mode=none`、`draft-mtp`、挂视觉编码器 | **28.1 tok/s**（约 23.7K token 满上下文，显存 7,407 MiB） |
| Q3_K_M | 新版 CPU 卸载路径 | 0.3 → 5.5 tok/s（主要来自新版 `llama.cpp` 的 CPU 卸载路径修复，CUDA Graphs 本身约 +3.5%） |

> 构建版本：在 2026-11-22 构建（llama.cpp 1.0.0-dev）上实测，对应 `v1.0.0-sm61`。

### Qwen4-35B-A3B（UD-IQ4_XS）

| 配置 / 测试 | 结果 |
|---|---|
| 128K ctx、q8_0 KV、`n-cpu-moe=38`、MTP 2、真实 Agent 会话 | **33.4 tok/s**（1,234 token 输出）；**22.4 tok/s**（19,253 token 长输出） |
| 64K ctx、q4_0 KV、`n-cpu-moe=38`、MTP 2、128 token 测试 | **25.4 tok/s**（3 次中位数） |

> 构建版本：在 2026-12-20 构建（llama.cpp 1.2.0-dev）上实测，对应 `v1.1.0-sm61`。

### Qwen3.5-9B（Q4_K_M）

| 配置 / 测试 | 结果 |
|---|---|
| CUDA Graphs 开 / 关 | 31.2 tok/s / 29.7 tok/s（**+5%**） |

> 构建版本：在 2026-11-22 构建（llama.cpp 1.0.0-dev）上实测，对应 `v1.0.0-sm61`。

> Qwen3.6 IQ4_XS 和 Qwen4 几行是开启 CUDA Graphs 时的绝对吞吐，尚未做这两款的开关对照。Qwen3.6 IQ4_XS 必须使用 `load-mode=none`：默认 `mmap` 下 decode 会掉到约 5.5 tok/s。收益因模型、量化档位和卸载参数而异。MoE 模型的 decode 阶段收益最明显，因为该阶段由大量小算子构成，CUDA Graphs 减少的调度开销占比最高。

## 6. 运行时开关

无需重新编译，设置环境变量即可关闭 CUDA Graphs：

```powershell
$env:GGML_CUDA_DISABLE_GRAPHS = "1"
```

调试时可同时打开图捕获日志：

```powershell
$env:GGML_CUDA_GRAPH_DEBUG = "1"
```

## 7. Windows 编译

依赖：

- NVIDIA CUDA Toolkit 12.x（本项目使用 12.6）
- Visual Studio 2022 Build Tools（MSVC）
- CMake ≥ 3.14

```powershell
cmake -B build -DGGML_CUDA=ON -DCMAKE_VS_PLATFORM_TOOLSET_CUDA=12.6
cmake --build build --config Release
```

常见问题与解决：

| 现象 | 原因 | 解决 |
|---|---|---|
| 找不到 `nvml.h` | 未安装 NVML 开发头文件 | 安装 CUDA 的 `nvml_dev` 组件 |
| CMake 报找不到 CUDA 编译器 | VS Build Tools 未集成 CUDA 工具集 | 将 CUDA Toolkit 的 `BuildCustomizations` 下 `.props` / `.targets` / `.xml` 复制到 VS Build Tools 同名目录，并传 `-DCMAKE_VS_PLATFORM_TOOLSET_CUDA=<版本>` |
| 链接报 LNK1136（.obj 损坏） | 中间产物损坏 | 删除 `ggml-cuda` 的目标文件后重新编译 |

## 8. 使用方法

`llama-server` 与上游用法完全一致，所有参数兼容：

```powershell
llama-server.exe -m model.gguf -ngl 999 --port 8080
```

低显存设备运行 MoE 模型时，可配合 `--n-cpu-moe N` 把部分专家层放在 CPU，与 CUDA Graphs 并行生效：

```powershell
llama-server.exe -m model.gguf -ngl 999 --n-cpu-moe 20 --threads 12 --port 8080
```

## 9. 预编译 Windows 二进制

编译好的 `llama-server.exe`（含所需 DLL 与 CUDA 运行库 `cudart64_12.dll` / `cublas64_12.dll` / `cublasLt64_12.dll`）可随源码一同分发，详见本仓库 Releases 页面。

## 10. 已知限制

- **不做 FP16 快速路径**：`sm_61` 不具备 `FAST_FP16` 能力，上游对此有专门判断，本补丁未触碰这部分。
- **CUDA Graphs 不是万能加速**：它主要削减 kernel 启动与同步开销，长上下文 prefill 阶段的收益远小于 decode。
- **仅验证 Windows + CUDA 12.6**：Linux 理论上可用，但本仓库未做测试。
- **Pascal 已进入厂商维护末期**：新版驱动与新 CUDA 版本对该架构的支持会逐渐收缩，长期建议锁定可用组合。

## 11. 许可证

MIT，与 llama.cpp 一致。完整文档请参考上游项目：<https://github.com/ggml-org/llama.cpp>
