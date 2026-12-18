# sawfwair/mere-run

⭐ 102 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/sawfwair/mere-run) · [官网](https://mere.run) · 组织维护

**本地 AI 运行时：CLI 生成图文音视频并托管 OpenAI 兼容 API**

面向开发者与创作者的本地 AI 运行时，以 CLI（mere.run）为核心，覆盖文本对话、图像/视频/音乐/音效/语音生成、视觉分析与三维重建等流程，并提供模型下载管理、LoRA 适配器训练、评测、可移植工作流图，以及回环 OpenAI 兼容 API 服务。Apple Silicon macOS 为主要平台，另提供无头 Linux CUDA 包；macOS Studio 应用与 iOS 客户端共用同一 CLI、模型库与运行历史。模型许可与内存需求各异，下载前需查看目录条目并运行 preflight。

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

- 命令行覆盖文本、图像、视频、音乐、语音、视觉、三维等多类生成与分析工作流
- 提供 OpenAI 兼容的 chat/embeddings/images/speech/transcription API 服务
- 支持本地 LoRA 适配器训练、评测包运行与模型基准检查
- 类型化工作流图支持本地、SSH 或 relay 执行，可恢复、可重试

## 适用场景

- 在 Apple Silicon 机器上离线运行文本与多模态模型
- 本地生成与编辑图像、视频、音乐和语音
- 为本地模型暴露 OpenAI 兼容 API 供客户端接入
- 训练并管理 LoRA 适配器与运行评测

## 场景标签

`图像生成` `视频生成` `语音合成` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: mere.run is a local AI runtime for developers and creators. Use its command-line
> L14: geospatial data. You can also train adapters, evaluate models, serve an
> L17: Apple Silicon macOS is the primary platform. Headless Linux CUDA packages are
> L108: |API serving|`api serve`, `open-webui quickstart`, `model runtime`, `status`|OpenAI-compatible chat, embeddings, i

## 星数曲线

```mermaid
xychart-beta
    title "sawfwair/mere-run 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 95 --> 103
    line [96, 97, 98, 99, 100, 101, 102, 102]
```

2026-11-19 96 → 2026-12-18 102（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `2b1135b53bfb` · [字段定义](../../DATASET.md)*
