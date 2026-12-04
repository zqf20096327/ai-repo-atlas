# beautifulrem/forge-neo-remi

⭐ 2,064 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/beautifulrem/forge-neo-remi) · 个人维护 · 中文 README

**基于 Forge Neo 的图像生成 Web UI，用 React 替换 Gradio**

Forge Neo 的下游分支，保留其生成引擎、模型目录、设置与 /sdapi/v1 API，用 FastAPI 服务器和 React 前端替换 Gradio 界面。任务经磁盘持久化队列处理，重启后历史与待办保留。支持 Anima、Qwen-Image、FLUX 系列等 DiT 模型，内置 ADetailer、ControlNet 等扩展，提供 REST/WebSocket API（/api/v2）与版本化扩展 API。注意：非官方 Forge Neo 发行版，Gradio 类第三方扩展需迁移到其扩展 API 才能加载；当前为 0.0.x alpha 系列。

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

- 持久化任务队列：重启后历史与排队任务保留
- 支持 Anima、Qwen-Image、FLUX、SD3.5 等多模型家族及 GGUF/FP8 格式
- Linear Pipelines 将提示扩写、生成、精修串联为一个任务
- Apple Silicon 可通过 MPS 运行，AMD 经 ROCm Docker 镜像支持

## 适用场景

- 在浏览器中批量生成与管理 AI 图像
- 用队列和流水线串联扩写、生成、精修流程
- 在 Apple Silicon 或 AMD GPU 上本地运行扩散模型

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A Forge Neo–based image generation web UI with a React interface, a persistent job queue, and support for current 
> L14: Forge Neo Remi is a downstream branch of Forge Neo, which itself descends from Forge and the AUTOMATIC1111 WebUI. I
> L71: |Family|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "beautifulrem/forge-neo-remi 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 578 --> 2199
    line [713, 1050, 1242, 1538, 1876, 2064]
```

2026-11-28 713 → 2026-12-04 2,064（+1,351）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `135f6774e0bd` · [字段定义](../../DATASET.md)*
