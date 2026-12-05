# beautifulrem/forge-neo-remi

⭐ 2,096 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/beautifulrem/forge-neo-remi) · 个人维护 · 中文 README

**基于 Forge Neo 的图像生成 Web UI，带任务队列与 React 界面**

Forge Neo 的下游分支，保留其生成引擎、模型目录与 /sdapi/v1 API，用 FastAPI 服务器加 React 前端替换 Gradio 界面。任务经磁盘队列持久化，重启后历史与待处理作业保留。支持 DiT 系列图像与部分视频模型（Anima、Qwen-Image、FLUX、SD3.5 等），内置 ControlNet、ADetailer 等扩展，提供 REST/WebSocket API 与版本化扩展接口。需 Python 3.13 与 Node.js 构建，AGPL-3.0 许可，第三方 Gradio 扩展需移植后才能加载。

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

- 磁盘持久化任务队列，支持重排、暂停、编辑与流水线串联
- 支持多家族 DiT 模型（Anima/Qwen-Image/FLUX/SD3.5 等）及 GGUF、FP8、SVDQuant 等格式与加速
- React 界面含移动端布局、中英切换、img2img 分层编辑器与图像 lineage 追溯
- 提供 /api/v2 REST 与 WebSocket API 及 remi.ui v1 扩展 API

## 适用场景

- 本地部署图像生成工作台并管理生成队列与历史
- 用 ControlNet 与流水线跑批量生成与细化流程
- 在 Apple Silicon (MPS) 上运行扩散模型生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A Forge Neo–based image generation web UI with a React interface, a persistent job queue, and support for current 
> L14: Forge Neo Remi is a downstream branch of Forge Neo, which itself descends from Forge and the AUTOMATIC1111 WebUI. I

## 星数曲线

```mermaid
xychart-beta
    title "beautifulrem/forge-neo-remi 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 575 --> 2234
    line [713, 1050, 1242, 1538, 1876, 2064, 2096]
```

2026-11-28 713 → 2026-12-05 2,096（+1,383）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3ae220d01f46` · [字段定义](../../DATASET.md)*
