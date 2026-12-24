# darkfibr/blackadder

⭐ 41 · C++ · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/darkfibr/blackadder) · 个人维护

**面向 AMD RDNA2/Mesa RADV 的裸机 C++17 Vulkan LLM 推理引擎**

基于 1picassoai/orochi 的 AGPL-3.0 分支，以单一 5.0 MB C++17 + Vulkan 1.2 静态二进制在 AMD RDNA2/RDNA3/RADV 上运行 GGUF 格式模型，不依赖 CUDA/ROCm/Python。支持文本生成（含 Mamba-2 混合架构与 1M 上下文）、OpenAI 兼容 tool_calls、视觉（--mmproj）、图像生成（imagine）与音乐生成（compose），并提供 LoRA/DoRA 加载、HTTP API 与 Web UI。性能数据均在 RX 6800 XT 16 GB 环境实测，依赖 Mesa RADV 的 Vulkan 1.2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 5.0 MB C++17+Vulkan 1.2 静态二进制，0% CUDA/ROCm/Python
- 支持 nemotron_h_moe（Mamba-2 SSM + ReLU² MoE + NoPE GQA）与最高 1M 上下文
- 四模态：文本、视觉（--mmproj）、图像生成（imagine）、音乐生成（compose）
- 原生 OpenAI tools/tool_calls、流式 SSE 与多轮 role:tool

## 适用场景

- 在 AMD RX 6000/7000 系显卡上本地运行 GGUF 大模型
- 无 NVIDIA 环境下做长上下文（64K–1M）推理
- 本地生成图像与音乐
- 通过 OpenAI 兼容 tool_calls 搭建本地 agent

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5:  The 5.0 MB Zero-ROCm Omnimodal Bare-Metal C++17 + Vulkan 1.2 Engine for AMD RDNA2 / RDNA3 / Mesa RADV
> L6:  4 Modalities · 1 Static Binary · 45 Validated SPIR-V Shaders · 16 ASan+UBSan Suites · 0% CUDA · 0% ROCm · 0% Python
> L15:  AGPL-3.0

## 星数曲线

```mermaid
xychart-beta
    title "darkfibr/blackadder 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 23 --> 42
    line [24, 39, 41, 41]
```

2026-12-21 24 → 2026-12-24 41（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `86e15cebec27` · [字段定义](../../DATASET.md)*
