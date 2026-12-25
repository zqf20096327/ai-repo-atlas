# postory-io/postory

⭐ 101 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/postory-io/postory) · [官网](https://postory.io) · 组织维护

**自托管 AI 社媒排程器：生成帖子/视频/图片并统一日历发布**

开源社交媒体排程与 AI 内容生成工具：在 ChatGPT、Claude 或 Postory Agent 中生成帖子、图片与短视频，排入统一日历并定时发布到 12 个平台。支持三种接入方式：OpenRouter/Gemini API key、经 Claude Code/Codex/Grok 等订阅使用、本地模型（Ollama）。提供 MCP 端点、REST API、webhooks 与 n8n 集成以便接入流水线。Docker Compose 自托管，AGPL-3.0；自带 Cloud 仅用于发布与存储同步。需在各平台创建开发者应用获取密钥，部分平台要求公网 https 地址。每周发送安装量遥测，可通过环境变量关闭。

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

- 统一日历排程发布到 12 个社交平台
- 三种 AI 接入：API key、订阅（Claude Code/Codex 等）、Ollama 本地模型
- MCP 端点、REST API、webhooks 与 n8n 集成
- 生成短视频、产品图与轮播图

## 适用场景

- 自托管管理多平台社媒账号的定时发布
- 用 AI 批量生成帖子、广告视频和轮播图
- 通过 n8n/MCP 把发帖接入自动化工作流

## 场景标签

`工作流自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Postory is an open-source AI social media scheduler.
> L6:  Create posts, photos and short videos in ChatGPT, Claude or the Postory Agent.
> L46: Connect an AI agent over MCP at `https://your-domain.example/mcp`. Or use n8n, the REST API (its reference is at `/

## 星数曲线

```mermaid
xychart-beta
    title "postory-io/postory 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 34 --> 107
    line [40, 58, 77, 90, 101]
```

2026-12-21 40 → 2026-12-25 101（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `129854e94d1c` · [字段定义](../../DATASET.md)*
