# postory-io/postory

⭐ 77 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/postory-io/postory) · [官网](https://postory.io) · 组织维护

**自托管 AI 社媒排程器：AI 生成帖子/视频/图片并统一排期发布**

Postory 是开源（AGPL-3.0）社交媒体排程与内容创建工具，支持 Instagram、YouTube、X、LinkedIn 等 11 个平台，在一个日历上排队和定时发布。内容生成部分支持三种方式：API key（OpenRouter/Gemini）、已有订阅（经 Claude Code、Codex、Grok Build 等）、以及 Ollama 本地模型；可生成帖子、图片、短视频、广告与轮播。集成方面通过 MCP、REST API、webhooks 与 n8n 接入流水线。需 Docker Compose 部署；向他人开放账号连接需平台应用审核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单日历统一排期与发布到 11 个社交平台
- 三种 AI 接入方式：API key、现有订阅、Ollama 本地模型
- 生成图片、短视频、产品照与轮播内容
- 提供 MCP 端点、REST API、webhooks 与 n8n 集成

## 适用场景

- 为多个社交账号统一排期并自动按时发布
- 用自有 AI key 或本地模型生成营销帖与短视频
- 通过 n8n/MCP 把发帖接入内容流水线
- 以自托管替代云 SaaS 管理社媒发布

## 场景标签

`AI 写作` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  Postory is an open-source AI social media scheduler.
> L6:  Create posts, photos and short videos in ChatGPT, Claude or the Postory Agent.
> L34: Every agent and every post on one calendar, out on time to every network. Posting slots, a queue and drag and drop,

## 星数曲线

```mermaid
xychart-beta
    title "postory-io/postory 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 37 --> 80
    line [40, 58, 77]
```

2026-12-21 40 → 2026-12-23 77（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `635db03edf17` · [字段定义](../../DATASET.md)*
