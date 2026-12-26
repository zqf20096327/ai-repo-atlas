# genfeedai/genfeed.ai

⭐ 13 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/genfeedai/genfeed.ai) · [官网](https://genfeed.ai/self-hosted) · 组织维护

**自托管内容代理：生成视频/图像/帖文并审核发布**

开源内容引擎：用户输入提示词，生成图像、视频、文本、语音与音频，草稿进入发布队列，经人工批准后发布到 X、LinkedIn、Instagram、TikTok、YouTube 等已连接渠道。可通过 Web 应用、CLI、REST API 或经 MCP 接入的外部 AI agent 驱动同一流程，MCP 预设为批准优先（发布需人工确认）。技术栈为 Bun/Turborepo + Next.js + NestJS + PostgreSQL/Prisma + Redis/BullMQ，提供 SaaS、社区自托管、macOS Desktop 三种部署模式，AGPL-3.0 许可，0.x 阶段存在破坏性变更。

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

- 生成图像、视频、文本、语音、音频，支持本地或自带密钥执行
- MCP server（端口 3014）允许外部 agent 生成、草拟与排期，发布需人工批准
- 可视化工作流编辑器与内容库、品牌、排期、发布管理
- 同一代码三种部署模式：SaaS、Community 自托管、macOS Desktop

## 适用场景

- 自托管一套内容生成与发布流水线，发布前人工审核
- 让已有的 AI agent（如 Claude Code）通过 MCP 代为创建和排期帖文
- 用可视化工作流模板自动完成从检索到草稿的内容流程

## 场景标签

`工作流自动化` `图像生成` `视频生成` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5: Create on-brand videos, images and posts, then review and publish to your
> L124: The standard MCP preset is approval-first: an agent can generate, draft, and schedule, but
> L146: - Generate images, video, text, voice, and audio with local or bring-your-own-key

## 星数曲线

```mermaid
xychart-beta
    title "genfeedai/genfeed.ai 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 14
    line [10, 12, 13, 13]
```

2026-11-29 10 → 2026-12-26 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6098bf2dd1e7` · [字段定义](../../DATASET.md)*
