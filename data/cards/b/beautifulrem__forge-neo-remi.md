# beautifulrem/forge-neo-remi

⭐ 5,844 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/beautifulrem/forge-neo-remi) · 个人维护 · 中文 README

**基于 Forge Neo 的 React 界面 AI 图像生成工作台**

Forge Neo 的下游分支，保留其生成引擎、模型目录与 /sdapi/v1 API，用 FastAPI 服务器加 React 前端替换 Gradio 界面。任务经磁盘队列持久化，重启后历史与待办保留；支持重排/暂停/编辑任务、Linear Pipelines 串联多步骤流程；内置 ADetailer、ControlNet 等扩展，提供版本化扩展 API 与 REST/WebSocket API。支持 Anima、Qwen-Image、FLUX、SD3.5 等模型家族，含 GGUF/FP8 等格式与多种加速选项。注意 Gradio 类第三方扩展需移植后才可加载。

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

- FastAPI + React 界面替代 Gradio，磁盘持久化任务队列
- 支持 Anima/Qwen-Image/FLUX/SD3.5 等多模型家族，含 GGUF、FP8 格式
- Spectrum 步跳、Sparse Attention、torch.compile 等多种加速路径
- Apple Silicon MPS 运行，AMD GPU 经 ROCm Docker 镜像支持

## 适用场景

- 本地生图并管理持久化的生成任务历史
- 用 ControlNet/ADetailer 等扩展做图生图与细化流程
- 在 Apple Silicon Mac 上运行 DiT 模型生图
- 通过 REST/WebSocket API 将生图接入自动化流程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L14: Forge Neo Remi is a downstream branch of Forge Neo, which itself descends from Forge and the AUTOMATIC1111 WebUI. I
> L3: **A Forge Neo–based image generation web UI with a React interface, a persistent job queue, and support for current 

## 星数曲线

```mermaid
xychart-beta
    title "beautifulrem/forge-neo-remi 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1479 --> 6246
    line [1876, 2064, 2096, 2418, 2599, 2806, 3090, 3100, 3367, 3545, 3733, 3953, 4038, 4032, 4029, 4030, 4029, 4022, 4018, 4610, 4893, 4892, 4888, 4887, 5849, 5846, 5846]
```

2026-12-03 1,876 → 2027-01-02 5,846（+3,970）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `057940de1d45` · [字段定义](../../DATASET.md)*
