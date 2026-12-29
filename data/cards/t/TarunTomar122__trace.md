# TarunTomar122/trace

⭐ 14 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/TarunTomar122/trace) · [官网](https://www.yourtrace.online) · 个人维护

**自托管每日科技与 AI 新闻摘要：聚合 100+ 源生成五分钟邮件**

Trace 每天从 RSS/Atom、Hacker News、Reddit、Product Hunt、X 等一百多个来源抓取科技与 AI 新闻，将同一事件的多篇报道合并为一张卡片，按覆盖度、来源权重、时效与 LLM 编辑（OpenAI 结构化输出）排序并生成摘要。交付形态包括网页 feed、可定制的每日邮件、公开归档、Android 应用、Chrome 新标签页扩展，以及只读远程 MCP 服务器供 AI agent 读取。支持 Docker Compose 一键自托管或逐模块运行，部署需 OpenAI API key 与 Firebase 项目，排序/摘要成本按文章数而非读者数缓存控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同事件多源合并为单卡片，附全部来源
- LLM 编辑（OpenAI structured outputs）参与排序与摘要，模型发布新闻 36 小时内独占槽位
- 只读远程 MCP 服务器，OAuth 2.1+PKCE 授权，支持 Claude/ChatGPT/Cursor 等客户端接入
- Docker Compose 自托管栈：LocalDB + pipeline + web app，2 核 2 GB 可运行

## 适用场景

- 每天用一封邮件快速浏览科技与 AI 头条
- 让 AI agent（Claude Code、Codex、Gemini CLI 等）读取每日简报
- 自托管一套私人新闻聚合与摘要服务
- 通过 JSON 配置添加或移除新闻源并调整权重

## 场景标签

 · 领域:资讯聚合/内容工具

## 证据(README 行号)

> L30: Trace is a read-only remote MCP server at `https://www.yourtrace.online/api/mcp`.
> L65: - **Ranking.** Coverage, source weight, recency and an LLM editor (OpenAI
> L93: Prerequisites: Docker with Compose v2, an OpenAI API key, and a free Firebase

## 星数曲线

```mermaid
xychart-beta
    title "TarunTomar122/trace 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-09", "2026-12-29"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-11-30 12 → 2026-12-29 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `f5929d11a6c2` · [字段定义](../../DATASET.md)*
