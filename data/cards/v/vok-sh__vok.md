# vok-sh/vok

⭐ 46 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/vok-sh/vok) · [官网](https://vok.sh) · 组织维护

**零 Python 本地 LLM 与多模态推理引擎及自举 LLVM 编译器**

一个原生二进制平台，包含三条主线：本地 LLM 服务（提供 OpenAI/Anthropic/MCP API 与监控面板）、25+ 多模态模型族（图像/视频/3D/语音/OCR）的进程内 GPU 推理，以及以 TypeScript 语法通过 LLVM 编译为独立原生二进制的自举编译器，附带 VokDB 数据库与 .vhtml 实时 Web 应用。安装为各平台预编译 CLI，无 Python 与云账号要求；当前处于 Developer Preview 0.y.z 阶段，1.0 前语法、ABI 与库名可能变更。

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

- 单二进制提供 OpenAI/Anthropic/MCP API 与 /monitor 仪表盘，覆盖 NVIDIA/AMD/Apple Silicon
- 25+ 多模态模型族的进程内 GPU 推理，零 Python/PyTorch/ComfyUI
- TypeScript 语法经 LLVM 编译为约 984 KiB 静态二进制，附 VokDB（PostgreSQL 16 线协议）
- 内置 PDF/XLSX/glTF/QUIC/WebRTC 等格式与协议支持

## 适用场景

- 在本地 GPU/CPU 上运行 LLM 并通过 OpenAI 兼容 API 接入应用
- 用一条命令做图像生成、视频生成、转写或 3D 物体重建
- 把 TypeScript 代码编译为无外部运行时的原生二进制或实时 Web 应用

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L3: **Zero-Python local LLM & multimodal (image, video, audio, 3D) inference engine — built in a self-hosted LLVM langua
> L138: |AI inference|`ai`|Local LLM serving (`vok serve`, OpenAI/Anthropic/MCP APIs), diffusion image/video/audio/3D infe

## 星数曲线

```mermaid
xychart-beta
    title "vok-sh/vok 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 38 --> 47
    line [39, 41, 45, 46, 46]
```

2026-12-21 39 → 2027-01-01 46（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `618953aca210` · [字段定义](../../DATASET.md)*
