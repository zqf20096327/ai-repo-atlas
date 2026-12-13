# beautifulrem/forge-neo-remi

⭐ 3,367 · Python · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/beautifulrem/forge-neo-remi) · 个人维护 · 中文 README

**面向图像生成用户的 React 界面 AI 绘图工作台**

Forge Neo 的下游分支，保留其生成引擎、模型目录与 /sdapi/v1 接口，以 FastAPI 服务加 React 前端替换 Gradio 界面。任务经磁盘队列持久化，重启后保留历史与待处理作业。支持 Anima、Qwen-Image、FLUX 系列、SD3.5 等模型族，提供队列编排、Recipes、Linear Pipelines、画廊整理与 img2img 编辑器。扩展需迁移到 remi.ui v1 API，仅 Gradio 界面的第三方扩展在移植前不可加载。AGPL-3.0 许可，网络服务需公开源码。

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

- 磁盘持久化任务队列，重启后历史与作业保留
- 支持 Anima、Qwen-Image、FLUX、SD3.5 等多模型族及 GGUF/FP8 格式
- REST /api/v2 与 WebSocket API，版本化扩展 API（remi.ui v1）
- Apple Silicon MPS 支持，AMD GPU 经 ROCm Docker 镜像运行

## 适用场景

- 本地运行 DiT 模型批量生成图像并管理作业队列
- 用 ControlNet、ADetailer 等内置扩展做图生图编辑
- 通过 /sdapi/v1 或 /api/v2 接口集成到自有流程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A Forge Neo–based image generation web UI with a React interface, a persistent job queue, and support for current 
> L14: Forge Neo Remi is a downstream branch of Forge Neo, which itself descends from Forge and the AUTOMATIC1111 WebUI. I

## 星数曲线

```mermaid
xychart-beta
    title "beautifulrem/forge-neo-remi 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 448 --> 3632
    line [713, 1050, 1242, 1538, 1876, 2064, 2096, 2418, 2599, 2806, 3090, 3100, 3367]
```

2026-11-28 713 → 2026-12-13 3,367（+2,654）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `aeafc039e34a` · [字段定义](../../DATASET.md)*
