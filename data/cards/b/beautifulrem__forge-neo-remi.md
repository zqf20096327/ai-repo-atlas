# beautifulrem/forge-neo-remi

⭐ 1,242 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/beautifulrem/forge-neo-remi) · 个人维护 · 中文 README

**面向图像生成用户的 React 界面 AI 绘图工作台**

Forge Neo 的下游分支，保留其生成引擎、模型目录与 /sdapi/v1 API，用 FastAPI 服务器加 React 前端替换 Gradio 界面。任务经磁盘队列持久化，重启后历史与待办保留。支持 Anima、Qwen-Image、FLUX、Z-Image 等 DiT 模型家族，内置 ADetailer、ControlNet 等扩展，提供 REST/WebSocket API 与版本化扩展 API。需 Git、Python 3.13、Node.js 构建，NVIDIA GPU 或 Apple Silicon 运行；Gradio 类第三方扩展需迁移后才加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 磁盘持久化任务队列与 Linear Pipelines 串联生成流程
- 支持 Anima/Qwen-Image/FLUX 等多家族 DiT 模型与 GGUF/FP8 等格式
- 内置扩展 ADetailer、ControlNet，提供 /api/v2 REST 与 WebSocket API
- Apple Silicon MPS 运行并支持中英文界面切换

## 适用场景

- 在本地 GPU 上以网页界面生成和编辑 AI 图像
- 用队列和流水线批量管理生成任务
- 通过 /sdapi/v1 API 接入现有工具链

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A Forge Neo–based image generation web UI with a React interface, a persistent job queue, and support for current 
> L14: Forge Neo Remi is a downstream branch of Forge Neo, which itself descends from Forge and the AUTOMATIC1111 WebUI. I
> L25: - **Anima**: 2B, 2.9B, and 3.8B checkpoints, LoRA and ControlNet-LLLite reuse across model sizes, dedicated sampler

## 星数曲线

```mermaid
xychart-beta
    title "beautifulrem/forge-neo-remi 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 661 --> 1294
    line [713, 1050, 1242, 1242]
```

2026-11-28 713 → 2026-12-01 1,242（+529）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c9461d9a9bb6` · [字段定义](../../DATASET.md)*
