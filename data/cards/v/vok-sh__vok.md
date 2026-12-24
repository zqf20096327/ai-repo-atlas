# vok-sh/vok

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/vok-sh/vok) · [官网](https://vok.sh) · 组织维护

**零 Python 依赖的本地 LLM 与多模态推理引擎及 LLVM 编译器**

以自举 LLVM 语言（TypeScript 语法）实现的原生推理与编译平台：单一静态二进制提供 OpenAI/Anthropic/MCP 兼容的本地 LLM 服务与 /monitor 监控面板，另有 @vok/ai-media 运行 25+ 多模态模型家族（图像生成/视频/超分/3D GLB/语音克隆/ASR/OCR）。同仓库包含 Vok 编译器、VokDB（PostgreSQL 16 线协议）、实时 Web 应用框架与多语言 VM。提供 CLI 安装脚本与源码构建；标注为 Developer Preview 0.y.z，语法与 ABI 在 1.0 前仍会变动。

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

- 单一原生二进制提供 OpenAI/Anthropic/MCP API 与 /monitor 仪表板
- 25+ 多模态模型家族进程内 GPU 推理（CUDA/ROCm/Metal），零 Python/PyTorch/ComfyUI
- 自举 LLVM 编译器，984 KiB 静态二进制，支持 TypeScript 与 Vok 源文件
- VokDB 采用 PostgreSQL 16 线协议与列式分析

## 适用场景

- 在本地 GPU 上运行 LLM 服务并通过 OpenAI 兼容 API 接入
- 本地生成图像/视频/3D 资产与语音、转写音频
- 用 TypeScript 语法编译独立原生程序与实时 Web 应用
- 自托管带列式 SQL 的 VokDB 数据库

## 场景标签

`推理引擎` `多模态` `图像生成` `语音合成` · 领域:内容生成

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `b7abf588cd83` · [字段定义](../../DATASET.md)*
