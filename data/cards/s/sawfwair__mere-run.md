# sawfwair/mere-run

⭐ 99 · Swift · MIT · 推送 2026-11-29 · [GitHub](https://github.com/sawfwair/mere-run) · [官网](https://mere.run) · 组织维护

**面向开发者和创作者的本地多模态 AI 运行时与 CLI**

mere.run 是一个本地 AI 运行时，通过 CLI 生成图像、视频、音乐、语音、音效，运行文本/多模态模型，并覆盖视觉分析、深度与 3D 重建、地理空间推理、LoRA 适配器训练、模型评测、可移植工作流图执行。提供回环 OpenAI 兼容 API 服务与模型管理（拉取预检、清单校验、内存限制）。主平台为 Apple Silicon macOS，另提供 Linux CUDA 包；附 macOS Studio 应用与 iOS 客户端。模型许可与内存要求因模型而异，需在下载前自行审查。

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

- 统一 CLI 覆盖文本/图像/视频/音乐/语音/视觉/3D/地理空间推理
- OpenAI 兼容 API 服务（chat、embeddings、images、speech、transcription）
- 本地 LoRA 适配器训练与评测包运行、基准、推广回执
- 类型化工作流图与不可变任务包，支持本地/SSH/relay 执行

## 适用场景

- 在 Apple Silicon Mac 上本地生成图像、视频与音乐
- 本地部署 OpenAI 兼容 API 供应用接入
- 训练与管理 LoRA 适配器并跑评测
- 对图像/视频做分割、追踪、OCR、深度与 3D 重建

## 场景标签

`图像生成` `视频生成` `多模态` `微调` · 领域:内容生成

## 证据(README 行号)

> L12: mere.run is a local AI runtime for developers and creators. Use its command-line
> L14: geospatial data. You can also train adapters, evaluate models, serve an
> L17: Apple Silicon macOS is the primary platform. Headless Linux CUDA packages are

## 星数曲线

```mermaid
xychart-beta
    title "sawfwair/mere-run 星数(近 12 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 84 --> 100
    line [85, 86, 87, 85, 89, 90, 94, 96, 97, 98, 99, 99]
```

2026-10-28 85 → 2026-11-30 99（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `1b447c93243f` · [字段定义](../../DATASET.md)*
