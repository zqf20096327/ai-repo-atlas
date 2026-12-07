# sawfwair/mere-run

⭐ 100 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/sawfwair/mere-run) · [官网](https://mere.run) · 个人维护

**面向开发者和创作者的本地 AI 媒体生成与推理运行时**

mere.run 是一个本地 AI 运行时，通过 CLI 提供图像生成、文本对话、语音合成与转录、音乐/视频生成、视觉分析、3D 重建、地理空间推理等命令，并支持 LoRA 适配器训练、模型评估和可移植工作流图。内置模型管理（pull/info/preflight）与 OpenAI 兼容 API 服务器。以 Apple Silicon macOS 为主要平台，同时提供 headless Linux CUDA 包；仓库附带核心库与 mere.run 可执行文件，另有 macOS Studio 应用与 iOS 客户端。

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

- CLI 覆盖文本、图像、视频、音乐、语音、视觉、3D、地理空间等工作流
- 模型拉取含 preflight 检查、清单校验与许可条款确认
- 提供 OpenAI 兼容 API 服务器（chat/embeddings/images/speech 等）
- 支持本地 LoRA 适配器训练与评估包运行

## 适用场景

- 在没有托管推理服务的情况下本地生成图像/音乐/视频
- 通过 OpenAI 兼容 API 在本机为应用提供模型服务
- 本地训练 LoRA 适配器并运行模型评估
- 在 Apple Silicon 机器上运行多模态推理工作流

## 场景标签

`图像生成` `语音合成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L12: mere.run is a local AI runtime for developers and creators. Use its command-line
> L17: Apple Silicon macOS is the primary platform. Headless Linux CUDA packages are

## 星数曲线

```mermaid
xychart-beta
    title "sawfwair/mere-run 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-07"]
    y-axis "stars" 84 --> 101
    line [85, 89, 90, 94, 96, 97, 98, 99, 100, 100]
```

2026-11-07 85 → 2026-12-07 100（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `243fc6a49d25` · [字段定义](../../DATASET.md)*
