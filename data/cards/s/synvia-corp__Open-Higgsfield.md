# synvia-corp/Open-Higgsfield

⭐ 401 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/synvia-corp/Open-Higgsfield) · [官网](https://videorouter.sh/open-higgsfield/docs) · 组织维护 · 中文 README

**开源的 AI 图像/视频/音频生成工作室，含 240+ 模型与四个工作室**

以 Web 应用、桌面安装包、CLI 与 MCP 服务器形式提供的生成工作室：图像（文生图、参考图编辑、放大）、视频（文/图/参考生视频、延长、唇同步、换脸）、音频（TTS、声音克隆、音乐）三类生成，以及 AI Agent、Ads/Marketing/Shorts/Faceless 工作室和可保存重跑的 Workflows。云端生成通过用户自带的 VideoRouter/OpenRouter/Vercel API key 计费，19 个模型可经 stable-diffusion.cpp 或 Wan2GP 在本机 GPU 运行。MIT 许可，README 声明与 Higgsfield 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 240+ 图像/视频模型，通过自带 API key 接入云端生成
- 19 个模型支持本机 GPU 推理（stable-diffusion.cpp / Wan2GP，Mac 一键装引擎）
- 提供 CLI、MCP 服务器、HTTP API 与多语言界面（含简体中文）
- AI Clipping 从长视频自动选取并剪切短视频片段

## 适用场景

- 自托管一个图像/视频/音频生成工作室，用自己的 API key 计费
- 为产品广告和短视频频道批量生成营销内容
- 在本机 GPU 上离线跑图像与视频模型
- 通过 MCP 在 Claude Code/Cursor 中调用生成能力

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: > **The free, open-source alternative to Higgsfield.** Make images, videos, audio and finished clips with more than 
> L41: |**On your own GPU (no key)**|19 models: Z-Image, SDXL, Stable Diffusion 1.5, FLUX, Qwen-Image (pictures); MiniMax 
> L191: - **AI Agent:** describe what you want; it plans, asks you to confirm, then generates. Pick a Skill for a guided f

## 星数曲线

```mermaid
xychart-beta
    title "synvia-corp/Open-Higgsfield 星数(近 16 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 53 --> 432
    line [84, 175, 243, 259, 278, 289, 291, 298, 300, 312, 318, 320, 344, 383, 388, 401]
```

2026-12-07 84 → 2026-12-24 401（+317）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `7700f3074c42` · [字段定义](../../DATASET.md)*
