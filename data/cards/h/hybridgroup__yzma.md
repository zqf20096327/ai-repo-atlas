# hybridgroup/yzma

⭐ 700 · Go · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/hybridgroup/yzma) · [官网](https://yzma.ai) · 组织维护

**Go 开发者在应用中直接集成 llama.cpp 做本地推理的库**

yzma 是一个 Go 库与配套命令行工具，让 Go 应用通过 llama.cpp 预编译库在本机运行 LLM/VLM 推理。机制上使用 purego 和 ffi 绑定，无需 CGo 与 C 编译器，函数调用在同一进程内完成、不需要外部模型服务器；yzma install 可按平台下载 llama.cpp 预构建库并做 SHA-256 校验，支持 CUDA、Metal、OpenVINO、Vulkan、ROCm 等硬件加速，也可经 TinyGo 编译为 WebAssembly 在浏览器运行。文档列出了与 llama.cpp 各版本号的兼容对照表；运行需自行准备 GGUF 模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 purego/ffi 直接调用 llama.cpp，无需 CGo 和 C 编译器
- 同进程调用 llama.cpp，不依赖外部模型服务器
- 支持 CUDA/Metal/OpenVINO/Vulkan/ROCm 硬件加速，自动检测 CUDA 与 ROCm
- TinyGo+WebAssembly 在浏览器运行，模型不离开用户机器

## 适用场景

- 在 Go 应用中直接嵌入本地 LLM 推理
- 在浏览器端运行文本生成或图像理解功能
- 跨平台部署模型推理，包括树莓派、Jetson 与 Arduino UNO Q

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: `yzma` lets you write Go applications that directly integrate `llama.cpp` for fully local inference using hardware a
> L228: The idea is to make it easier for Go developers to use language models as part of "normal" applications without ha

## 星数曲线

```mermaid
xychart-beta
    title "hybridgroup/yzma 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 682 --> 701
    line [683, 684, 685, 686, 688, 691, 692, 695, 694, 696, 697, 698, 700, 700]
```

2026-12-02 683 → 2026-12-31 700（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e78749553774` · [字段定义](../../DATASET.md)*
