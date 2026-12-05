# sawfwair/mere-run

⭐ 100 · Swift · MIT · 推送 2026-12-04 · [GitHub](https://github.com/sawfwair/mere-run) · [官网](https://mere.run) · 个人维护

**面向开发者与创作者的本地多模态 AI 运行时 CLI**

mere.run 是一个本地 AI 运行时，通过 CLI 提供媒体生成、语言模型推理、图像与地理空间数据分析、LoRA 适配器训练、模型评测与 OpenAI 兼容 API 服务。核心机制包括模型目录拉取（含预检与许可确认）、可移植工作流图（支持本地/SSH/relay 执行）、模型加载与内存管理。主要平台为 Apple Silicon macOS，另提供 Linux CUDA 包，并配有 macOS Studio 应用与 iOS 客户端。源码检出时可用 swift run 运行。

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

- 通过 CLI 运行文本、图像、视频、音乐、语音、3D 等工作流，并提供 OpenAI 兼容 API 服务
- 支持 LoRA 适配器本地训练与评测包评测、基准测试
- 可移植工作流图与不可变任务包，支持本地、SSH 或 relay 执行与断点续跑
- 提供 macOS Studio 应用与 iOS 客户端，共享模型库与运行历史

## 适用场景

- 在本地机器上运行图像、视频、音乐、语音生成而不依赖托管推理服务
- 为本地模型部署 OpenAI 兼容 API 并管理模型加载与内存上限
- 本地训练 LoRA 适配器并运行评测包
- 通过工作流图在多台机器上编排生成任务

## 场景标签

`图像生成` `视频生成` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: mere.run is a local AI runtime for developers and creators. Use its command-line
> L15: OpenAI-compatible API, and run portable workflow graphs.
> L17: Apple Silicon macOS is the primary platform. Headless Linux CUDA packages are

## 星数曲线

```mermaid
xychart-beta
    title "sawfwair/mere-run 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-05"]
    y-axis "stars" 84 --> 101
    line [87, 85, 89, 90, 94, 96, 97, 98, 99, 100, 100]
```

2026-11-02 87 → 2026-12-05 100（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d70c39da2210` · [字段定义](../../DATASET.md)*
