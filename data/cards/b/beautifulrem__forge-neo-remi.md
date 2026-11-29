# beautifulrem/forge-neo-remi

⭐ 1,050 · Python · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/beautifulrem/forge-neo-remi) · 个人维护 · 中文 README

**面向 AI 绘画用户的 Gradio-free Stable Diffusion WebUI 下游分支**

Forge Neo 的独立下游分支，基于 FastAPI + SQLite 队列 + React 19 SPA 构建，替代 Gradio 前端。提供持久任务队列、REST API（/api/v2、/sdapi/v1、WebSocket）、非节点式可组合工作流（Recipes 与线性多阶段流水线）、图库与资产谱系、参数 diff 对比。聚焦 Anima 2B/2.9B/3.8B 系列，并支持多类 DiT 模型、LoRA、ControlNet、GGUF/FP8 等量化格式；面向 8–24 GB 消费级 GPU 与 Apple Silicon 统一内存。注意：旧 Gradio 第三方扩展需移植后方可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FastAPI + React 19 的 Gradio-free Web UI，含 REST API 与 WebSocket
- 持久任务队列与多阶段流水线（生成→精修→完成）及阶段缓存
- 支持 Anima 2B/2.9B/3.8B、SDXL、FLUX、Qwen-Image 等模型家族与 LoRA/ControlNet
- GGUF/FP8/INT8/NVFP4 等量化格式与 Apple Silicon MPS/MLX 支持

## 适用场景

- 本地消费级 GPU 上运行多家族文生图模型的 Web 工作台
- 通过 REST API 将图像生成接入自动化流程
- 用流水线与 Recipes 管理多阶段批量出图与参数复用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A zero-node, conflict-safe, studio-grade AI image creation workbench built on Stable Diffusion WebUI Forge Neo — A
> L14: Forge Neo Remi is a downstream distribution of Forge Neo, itself built on Stable Diffusion WebUI Forge and AUTOMATI
> L23: - **End-to-end creative loop.** Organize outputs with **Gallery Boards**, trace parent/child **Asset Lineage**, ins

## 星数曲线

```mermaid
xychart-beta
    title "beautifulrem/forge-neo-remi 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-11-29"]
    y-axis "stars" 680 --> 1083
    line [713, 1050]
```

2026-11-28 713 → 2026-11-29 1,050（+337）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `38dd9114652c` · [字段定义](../../DATASET.md)*
