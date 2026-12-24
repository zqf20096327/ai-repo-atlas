# postory-io/postory

⭐ 90 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/postory-io/postory) · [官网](https://postory.io) · 组织维护

**自托管的 AI 社媒排程与内容生成工具**

开源社交媒体排程器：在 ChatGPT、Claude 或内置 Postory Agent 中生成帖子、图片、短视频与轮播图，统一日历上排期发布到 TikTok、Instagram、YouTube、X、LinkedIn 等 12 个平台。支持自带 AI（API key、订阅通道或 Ollama 本地模型），通过 MCP、n8n、REST API 与 webhook 接入现有流水线，Docker Compose 一键自托管，亦可选用 Postory Cloud 做发布与存储同步。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一日历管理多个 agent 与手动创建的帖子，含发布时段、队列与拖拽排期
- 支持三种 AI 接入方式：API key（OpenRouter/Gemini）、订阅通道（Claude Code/Codex 等）、Ollama 本地模型
- 提供 MCP 端点、REST API、webhook 与 n8n 集成
- 12 个社交平台的官方开发者应用接入指南（含审核状态说明）

## 适用场景

- 为一个日历统一排期发布多平台社交内容
- 用自有 AI 订阅或本地模型生成帖子、图片与短视频
- 通过 n8n/MCP 把社媒发布接入自动化流水线

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5:  Postory is an open-source AI social media scheduler.
> L6:  Create posts, photos and short videos in ChatGPT, Claude or the Postory Agent.
> L46: Connect an AI agent over MCP at `https://your-domain.example/mcp`. Or use n8n, the REST API (its reference is at `/

## 星数曲线

```mermaid
xychart-beta
    title "postory-io/postory 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 35 --> 95
    line [40, 58, 77, 90]
```

2026-12-21 40 → 2026-12-24 90（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0c5a29c520cc` · [字段定义](../../DATASET.md)*
