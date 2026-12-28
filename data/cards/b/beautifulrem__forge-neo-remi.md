# beautifulrem/forge-neo-remi

⭐ 4,887 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/beautifulrem/forge-neo-remi) · 个人维护 · 中文 README

**基于 Forge Neo 的 React 界面 AI 图像生成工作台**

Forge Neo 的下游分支：保留其生成引擎、模型目录与 /sdapi/v1 API，用 FastAPI 服务和 React 前端替代 Gradio 界面。任务经磁盘队列持久化，重启后历史与待办保留。支持 Anima、Qwen-Image、FLUX 系列、SD3.5 等模型家族，提供队列编排、Recipes、Linear Pipelines、图库与 img2img 编辑、标签补全等工具，并有版本化扩展 API 与 REST/WebSocket 接口。需 Git、Python 3.13、Node.js 与 NVIDIA GPU 或 Apple Silicon，从源码克隆启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 保留 Forge Neo 生成引擎与 /sdapi/v1 API，前端替换为 FastAPI + React
- 磁盘持久化任务队列，支持重排/暂停/编辑与重启后恢复
- 支持 Anima、Qwen-Image、FLUX 系列、SD3.5、SDXL 等模型家族
- GGUF、FP8、NVFP4、SVDQuant 等格式与多种加速选项

## 适用场景

- 在本地部署一个不依赖 Gradio 的 AI 图像生成 WebUI
- 用队列与流水线批量编排生成、精修等多步任务
- 在同一界面管理多种 DiT 图像模型的生成与编辑

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: **A Forge Neo–based image generation web UI with a React interface, a persistent job queue, and support for current 
> L14: Forge Neo Remi is a downstream branch of Forge Neo, which itself descends from Forge and the AUTOMATIC1111 WebUI. I

## 星数曲线

```mermaid
xychart-beta
    title "beautifulrem/forge-neo-remi 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 666 --> 5277
    line [1050, 1242, 1538, 1876, 2064, 2096, 2418, 2599, 2806, 3090, 3100, 3367, 3545, 3733, 3953, 4038, 4032, 4029, 4030, 4029, 4022, 4018, 4610, 4893, 4892, 4888, 4887]
```

2026-11-29 1,050 → 2026-12-28 4,887（+3,837）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `18fe23adf8e4` · [字段定义](../../DATASET.md)*
