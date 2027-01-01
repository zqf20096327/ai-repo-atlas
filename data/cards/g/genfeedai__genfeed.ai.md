# genfeedai/genfeed.ai

⭐ 15 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/genfeedai/genfeed.ai) · [官网](https://genfeed.ai/self-hosted) · 组织维护

**面向创作者与团队的 AI 内容生成与发布自托管引擎**

开源内容引擎：用户通过提示词生成图片、视频、文本、语音等内容，经审批后发布到已连接的渠道（X、LinkedIn、Instagram、TikTok、YouTube）。提供 Web 界面、CLI、REST API 与 MCP server 四种驱动方式，也可接入用户已有的 AI agent。部署分 SaaS、社区自托管（Docker Compose）与 macOS Desktop 三种模式；自托管需 OpenRouter API key，组织计费功能在运行时按许可门控。代码以 AGPL-3.0 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 OpenRouter 调用模型生成图片、视频、文本、语音与音频（含 FLUX 1 Schnell 实例）
- MCP server 使外部 AI agent 可驱动同一生成/排程/发布流程
- 可视化工作流编辑器与内容库、品牌、排程、发布管理
- 发布需人工审批，MCP 预置 API key 仅能生成/草拟/排程

## 适用场景

- 为多个社交渠道生成并排程发布品牌内容
- 让 Claude Code、Cursor 等 agent 通过 MCP 直接操作内容工作流
- 自托管一套内容生成与审批流程

## 场景标签

`工作流自动化` `图像生成` `视频生成` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5: Create on-brand videos, images and posts, then review and publish to your
> L147: - Generate images, video, text, voice, and audio with local or bring-your-own-key
> L151:  REST API, or any AI agent over MCP

## 星数曲线

```mermaid
xychart-beta
    title "genfeedai/genfeed.ai 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 16
    line [10, 12, 13, 14, 15, 15]
```

2026-12-03 10 → 2027-01-01 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fd031c0f31ca` · [字段定义](../../DATASET.md)*
