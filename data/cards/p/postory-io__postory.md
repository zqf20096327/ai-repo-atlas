# postory-io/postory

⭐ 117 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/postory-io/postory) · [官网](https://postory.io) · 组织维护

**自托管 AI 社媒排期与内容创作工具，多平台发布**

开源社交媒体排期工具：支持 Instagram、TikTok、YouTube、X、LinkedIn 等 12 个网络的发布排期，统一日历管理（发布时段、队列、拖拽）。内容创作部分接入外部 AI（API key、订阅或本地模型）生成帖子、图片、竖版视频与轮播。提供 MCP 端点、REST API、webhook 与 n8n 集成。通过 Docker Compose 自托管，AGPL-3.0 许可，默认发送每周安装统计（可关闭）。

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

- 12 个社交网络统一日历排期，支持队列与拖拽
- Bring-your-own-AI：OpenRouter/Gemini key、订阅或 Ollama 本地模型
- MCP 端点、REST API、webhook 与 n8n 管道集成
- Docker Compose 一键自托管，Cloud 仅用于发布与存储

## 适用场景

- 把各社交平台的帖子统一排期到一张日历
- 用自带 AI 生成产品广告视频、图片和轮播再发布
- 通过 n8n 或 MCP 把发帖接入自动化流水线

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Postory is an open-source AI social media scheduler.
> L6:  Create posts, photos and short videos in ChatGPT, Claude or the Postory Agent.
> L46: Connect an AI agent over MCP at `https://your-domain.example/mcp`. Or use n8n, the REST API (its reference is at `/

## 星数曲线

```mermaid
xychart-beta
    title "postory-io/postory 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33 --> 123
    line [40, 58, 77, 90, 101, 102, 105, 108, 114, 116, 116]
```

2026-12-21 40 → 2027-01-02 116（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5eced2e66bb7` · [字段定义](../../DATASET.md)*
