# darkfibr/blackadder

⭐ 45 · C++ · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/darkfibr/blackadder) · 个人维护

**面向 AMD RDNA2/RADV 的 C++17+Vulkan LLM 推理引擎**

1picassoai/orochi 的 AGPL-3.0 fork，针对 AMD RDNA2/RDNA3 与 Mesa RADV Vulkan 1.2 的裸金属 C++17 推理引擎，编译为单个 5.0 MB 静态二进制，不依赖 CUDA/ROCm/Python。支持文本（含 Mamba-2 混合架构与 1M 上下文）、视觉（ViT OCR）、图像生成（FLUX/Qwen-Image 等）与音乐生成四种模态，提供 OpenAI 兼容 tools/tool_calls HTTP 服务端。宣称面向 16 GB RX 6800 XT 实测调优，声明 AGPL-3.0 许可并注明上游归属。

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

- 单二进制 C++17 + Vulkan 1.2，0% CUDA / 0% ROCm / 0% Python
- 支持 4 模态：文本/视觉 OCR/图像生成/立体声音乐生成
- 原生 OpenAI tools/tool_calls（流式 SSE + 多轮 role:tool）
- Mamba-2 混合架构下 4-bit KV 宣称可在 16 GB VRAM 内运行 1M 上下文

## 适用场景

- 在无 ROCm 的 Mesa RADV 驱动上运行 GGUF 大模型
- 搭建带工具调用的本地 agent 推理服务端
- 在 16 GB AMD 显卡上运行超长上下文模型
- 本地生成图像与音乐素材

## 场景标签

`推理引擎` `图像生成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L5:  The 5.0 MB Zero-ROCm Omnimodal Bare-Metal C++17 + Vulkan 1.2 Engine for AMD RDNA2 / RDNA3 / Mesa RADV
> L21: > **BLACKADDER** is an AMD RDNA2 / RDNA3 / Mesa RADV fork of **`1picassoai/orochi`** (`v0.2.3`, commit `3b83ead5`) 
> L25: Hardened for long-running agentic tool-calling servers on **AMD RX 6800 XT (RDNA2, Mesa RADV Vulkan 1.2)** (`0` `-W

## 星数曲线

```mermaid
xychart-beta
    title "darkfibr/blackadder 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 47
    line [24, 39, 41, 42, 43, 44, 45, 45]
```

2026-12-21 24 → 2027-01-02 45（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e67a856311c3` · [字段定义](../../DATASET.md)*
