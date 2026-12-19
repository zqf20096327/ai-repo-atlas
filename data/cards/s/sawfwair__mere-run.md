# sawfwair/mere-run

⭐ 102 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/sawfwair/mere-run) · [官网](https://mere.run) · 组织维护

**本地 AI 运行时 CLI：媒体生成、模型管理与 OpenAI 兼容 API**

面向开发者与创作者的本地 AI 运行时，通过 CLI 生成图像、视频、音乐、语音、音效，运行文本/多模态模型，并覆盖深度/3D 重建、地理空间推理、LoRA 适配器训练与模型评测。内置模型目录与 model pull 下载管理，可启动 OpenAI 兼容 API 服务，支持可移植工作流图（本地/SSH/relay 执行）。主平台为 Apple Silicon macOS，另提供 headless Linux CUDA 包，配套 macOS Studio 应用与 iOS 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一路径覆盖文本、图像、视频、音乐、语音、3D、地理空间等多类推理工作流
- model pull/catalog 提供模型下载计划预检、许可条款接受与校验状态
- OpenAI 兼容 API 服务（chat/embeddings/images/speech/transcription）
- 本地 LoRA 适配器训练与评测包/基准/提升凭据流程

## 适用场景

- 在 Apple Silicon Mac 上离线运行聊天与图像/视频/音乐生成
- 将本地模型以 OpenAI 兼容 API 供其他客户端调用
- 本地训练 LoRA 适配器并跑评测基准
- 对影像做分割、追踪、OCR、深度与 3D 重建

## 场景标签

`模型评测` `图像生成` `视频生成` `语音识别` · 领域:评测与运维

## 证据(README 行号)

> L12: mere.run is a local AI runtime for developers and creators. Use its command-line
> L15: OpenAI-compatible API, and run portable workflow graphs.
> L108: |API serving|`api serve`, `open-webui quickstart`, `model runtime`, `status`|OpenAI-compatible chat, embeddings, i

## 星数曲线

```mermaid
xychart-beta
    title "sawfwair/mere-run 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-19"]
    y-axis "stars" 96 --> 103
    line [97, 98, 99, 100, 101, 102, 102]
```

2026-11-20 97 → 2026-12-19 102（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6a0acbe237de` · [字段定义](../../DATASET.md)*
