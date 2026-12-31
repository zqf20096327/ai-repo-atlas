# yassinsolim/caldera

⭐ 193 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yassinsolim/caldera) · 个人维护

**AMD Radeon GPU 的本地 LLM 推理引擎与 OpenAI 兼容服务器**

从 Basalt fork 而来的单文件、零依赖 ROCm/HIP 推理引擎，面向 RDNA 2/3/3.5/4 架构的 AMD Radeon GPU（Linux 与 Windows），提供 OpenAI 兼容服务器、内置网页聊天 UI、基准测试工具（basalt-bench）。通过架构定制的 HIP/WMMA 内核、NVFP4 与 sub-4-bit STQ 量化包实现低显存/内存占用运行，支持混合 GPU+DRAM 的 MoE 推理与推测解码。需从源码以 CMake/Ninja 构建，模型以 .caldera/.basalt 预打包格式从 Hugging Face 获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 RDNA 2/3/3.5/4 多架构的原生 ROCm/HIP 后端
- OpenAI 兼容服务器与内置网页聊天 UI
- NVFP4 与 sub-4-bit STQ 量化包，Qwen4-35B-A3B 可完整装入 16 GB VRAM
- 支持多模态视频输入与推测解码

## 适用场景

- 在没有 NVIDIA CUDA 生态的 AMD 显卡上本地运行大语言模型
- 在 16 GB 显存的 Radeon 卡上运行 35B MoE 模型
- 通过 OpenAI 兼容 API 将本地模型接入应用

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: A single-binary, zero-dependency AMD ROCm/HIP inference engine and OpenAI-compatible server for large language model
> L7: Forked from Basalt, with custom HIP/WMMA kernels, RDNA 2/3/3.5/4 multi-architecture support, calibrated NVFP4 and su

## 星数曲线

```mermaid
xychart-beta
    title "yassinsolim/caldera 星数(近 12 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 211
    line [7, 13, 17, 32, 36, 40, 43, 48, 77, 114, 163, 193]
```

2026-12-19 7 → 2026-12-31 193（+186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `134ff75eb192` · [字段定义](../../DATASET.md)*
