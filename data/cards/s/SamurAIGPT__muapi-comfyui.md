# SamurAIGPT/muapi-comfyui

⭐ 87 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/SamurAIGPT/muapi-comfyui) · [官网](https://muapi.ai/playground/nano-banana) · 组织维护

**在 ComfyUI 中通过 MuAPI 调用 Seedance/Wan 等视频生成模型的节点包**

一套 ComfyUI 自定义节点，通过 MuAPI 聚合 API 接入 600+ 生成模型，覆盖文生图、图生图、文/图生视频、视频延展与编辑、口型同步、音频生成及图像增强等 12 类节点；其中 Seedance 2/2.5 Spicy、Wan 3.0 Spicy 与 MiniMax H3 为放宽审核路由。用户需自备 MuAPI API key，节点通过 HTTPS 调用云端服务，Save Video 节点仅接受 cdn.muapi.ai 的输出 URL。安装走 ComfyUI Manager 或 git clone。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个节点覆盖文生图、图生视频、视频编辑、音频与增强任务
- 通过单一 MuAPI API key 调用 600+ 模型（Seedance、Kling、Veo3、Flux 等）
- 提供 Generic 节点：任意 MuAPI 端点 + 原始 JSON 调用
- Save Video 节点仅接受 cdn.muapi.ai 的 HTTPS 输出 URL，路径限制在输出目录

## 适用场景

- 在 ComfyUI 工作流中生成 Seedance/Wan/Kling 视频
- 用放宽审核的 Spicy 路由生成视频（遵守服务商条款）
- 通过 Generic 节点调用任意 MuAPI 端点做自动化

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L1: # ComfyUI Spicy and Uncensored-Style AI Video: Seedance 2/2.5 and Wan 3.0 via MuAPI
> L14: **This repo:** ComfyUI nodes for Seedance, Wan and MiniMax spicy routes via MuAPI.
> L40: MuAPI is a generative media API aggregator giving you access to 600+ cutting-edge models: Seedance 2.0, Kling, Veo3

## 星数曲线

```mermaid
xychart-beta
    title "SamurAIGPT/muapi-comfyui 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-19", "2026-11-20", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 79 --> 88
    line [81, 80, 81, 82, 83, 84, 85, 86, 87, 87]
```

2026-11-02 81 → 2026-12-05 87（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `55422524af16` · [字段定义](../../DATASET.md)*
