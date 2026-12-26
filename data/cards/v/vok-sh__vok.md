# vok-sh/vok

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/vok-sh/vok) · [官网](https://vok.sh) · 组织维护

**面向开发者的零 Python 本地 LLM/多模态推理引擎与 LLVM 编译语言**

用自研 LLVM 语言（TypeScript 语法）编写的本地推理引擎：单个原生二进制提供 OpenAI/Anthropic/MCP 兼容的 LLM 服务、图像/视频/音频/3D 多模态推理（25+ 模型族）、VokDB 数据库与活动网页应用运行时。安装为约 984 KiB 静态二进制，无需 Python 与云账号；CUDA/ROCm/Metal/CPU 均可运行。处于 Developer Preview 0.y.z，语法与 ABI 在 1.0 前仍会变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制提供 OpenAI/Anthropic/MCP API 与 /monitor 面板
- 25+ 原生多模态模型族：图像生成、视频、3D、TTS/ASR、OCR
- 984 KiB 静态 ELF，零 glibc、零 Python、零 PyTorch
- VokDB 兼容 PostgreSQL 16 wire protocol

## 适用场景

- 在本地 GPU/CPU 上运行 LLM 与图像/视频/语音推理
- 用 TypeScript 语法语言编译生成原生二进制程序
- 自托管数据库与活动网页应用

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: **Zero-Python local LLM & multimodal (image, video, audio, 3D) inference engine — built in a self-hosted LLVM langua
> L24: ### Track 1 — Local LLM Serving (CUDA / ROCm / Metal / CPU)
> L136: |AI inference|`ai`|Local LLM serving (`vok serve`, OpenAI/Anthropic/MCP APIs), diffusion image/video/audio/3D infe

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `90b4f0a7e5ca` · [字段定义](../../DATASET.md)*
