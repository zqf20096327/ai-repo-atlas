# vok-sh/vok

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/vok-sh/vok) · [官网](https://vok.sh) · 组织维护

**零 Python 的本地 LLM 与多模态推理引擎，附带 LLVM 编译语言**

以自研 LLVM 语言（TypeScript 语法）实现的单一原生二进制工具：提供本地 LLM 服务（OpenAI/Anthropic/MCP API 接口与 /monitor 仪表盘）、25+ 多模态模型族（图像/视频/3D/语音/OCR）的进程内 GPU 推理，以及 VokDB 数据库、静态编译器与实时 Web 应用能力。面向需要本地推理与原生开发的开发者；安装为预编译二进制，也可从源码 bootstrap，需 LLVM 15+ 等构建工具链。当前为 Developer Preview 0.y.z，语法与 ABI 仍会变动。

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

- 单二进制提供 OpenAI/Anthropic/MCP API 本地 LLM 服务与 /monitor 仪表盘
- 25+ 原生多模态模型族：图像生成/编辑、视频、3D GLB/高斯溅射、语音克隆/TTS/ASR/OCR
- 自托管 LLVM 编译器，TypeScript 语法编译为约 984 KiB 静态原生二进制
- VokDB 数据库兼容 PostgreSQL 16 wire 协议，含 SIMD 列式分析

## 适用场景

- 在本地 GPU/CPU 上启动 LLM 服务并通过 OpenAI 兼容 API 调用
- 生成与处理图像、视频、3D 模型和语音，无需 Python/PyTorch 环境
- 用 TypeScript 语法编译独立的原生程序与实时 Web 应用

## 场景标签

`推理引擎` `图像生成` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Zero-Python local LLM & multimodal (image, video, audio, 3D) inference engine — built in a self-hosted LLVM langua
> L30: ### Track 1 — Local LLM Serving (CUDA / ROCm / Metal / CPU)
> L142: |AI inference|`ai`|Local LLM serving (`vok serve`, OpenAI/Anthropic/MCP APIs), diffusion image/video/audio/3D infe

## 星数曲线

```mermaid
xychart-beta
    title "vok-sh/vok 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 38 --> 42
    line [39, 41, 41]
```

2026-12-21 39 → 2026-12-24 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b5cebc42c037` · [字段定义](../../DATASET.md)*
