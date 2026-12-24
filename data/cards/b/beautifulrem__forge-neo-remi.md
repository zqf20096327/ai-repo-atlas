# beautifulrem/forge-neo-remi

⭐ 4,893 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/beautifulrem/forge-neo-remi) · 个人维护 · 中文 README

**基于 Forge Neo 的 React 界面 AI 图像生成工作台**

Forge Neo 的下游分支，保留其生成引擎、模型目录、设置与 /sdapi/v1 API，用 FastAPI 服务与 React 前端替换 Gradio 界面。任务经磁盘队列持久化，重启后历史与待处理任务保留。支持 Anima、Qwen-Image、FLUX、SD3.5 等模型家族，内置队列、管线、图库、img2img 编辑器、ControlNet 等扩展与 REST/WebSocket API。依赖 Git、Python 3.13、Node.js 构建，需 NVIDIA GPU 或 Apple Silicon，AMD 走 ROCm Docker 镜像；第三方 Gradio 扩展需移植后才能加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- React + FastAPI 替代 Gradio，任务队列落盘，重启不丢
- 支持 Anima、Qwen-Image、FLUX、SD 系列等 DiT 模型家族
- Linear Pipelines 串联提示上采样、生成、精修与收尾
- REST /api/v2 与 WebSocket API，版本化扩展 API 与内置 ADetailer/ControlNet 扩展

## 适用场景

- 在本地 GPU 上运行 Anima、FLUX、Qwen-Image 等模型生成图片
- 用队列和管线批量管理与串联图像生成任务
- 通过 /sdapi/v1 兼容 API 接入现有自动化流程
- 在 Apple Silicon Mac 上以 MPS 运行图像生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A Forge Neo–based image generation web UI with a React interface, a persistent job queue, and support for current 
> L14: Forge Neo Remi is a downstream branch of Forge Neo, which itself descends from Forge and the AUTOMATIC1111 WebUI. I

## 星数曲线

```mermaid
xychart-beta
    title "beautifulrem/forge-neo-remi 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 324 --> 4999
    line [713, 1050, 1242, 1538, 1876, 2064, 2096, 2418, 2599, 2806, 3090, 3100, 3367, 3545, 3733, 3953, 4038, 4032, 4029, 4030, 4029, 4022, 4018, 4610]
```

2026-11-28 713 → 2026-12-24 4,610（+3,897）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `518dff9397da` · [字段定义](../../DATASET.md)*
