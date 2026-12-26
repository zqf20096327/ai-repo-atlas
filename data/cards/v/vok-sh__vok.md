# vok-sh/vok

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/vok-sh/vok) · [官网](https://vok.sh) · 组织维护

**零 Python 依赖的本地 LLM 与多模态推理引擎及 LLVM 编译器**

one_liner 里补充：面向需要本地推理与原生开发环境的开发者

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 单原生二进制提供 OpenAI/Anthropic/MCP API 与 /monitor 监控面板
- 零 Python/PyTorch 的 25+ 多模态模型家族：图像生成、视频、TTS/ASR、3D GLB
- CUDA/ROCm/Metal/CPU 多后端，从 8 GB 笔记本到 H100
- 自举 LLVM 编译器，生成约 984 KiB 静态原生二进制

## 适用场景

- 在本地 GPU/CPU 上运行 LLM 并通过 OpenAI 兼容 API 接入
- 本地生成图像、视频、语音与 3D 资产
- 构建编译为原生二进制的实时 Web 应用

## 场景标签

`推理引擎` `多模态` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Zero-Python local LLM & multimodal (image, video, audio, 3D) inference engine — built in a self-hosted LLVM langua
> L32: One native binary serves OpenAI, Anthropic, and MCP APIs plus a live `/monitor` dashboard on NVIDIA from 8 GB lapto
> L141: |AI inference|`ai`|Local LLM serving (`vok serve`, OpenAI/Anthropic/MCP APIs), diffusion image/video/audio/3D infe
> L98: ## Maturity (Developer Preview `0.y.z`)

## 星数曲线

```mermaid
xychart-beta
    title "vok-sh/vok 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 38 --> 42
    line [39, 41, 41]
```

2026-12-21 39 → 2026-12-26 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `e83d20930115` · [字段定义](../../DATASET.md)*
