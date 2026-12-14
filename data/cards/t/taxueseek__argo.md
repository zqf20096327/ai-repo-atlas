# taxueseek/argo

⭐ 293 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/taxueseek/argo) · 个人维护 · 中文 README

**为 AI agent 提供跨 300+ 源、18 种语言的本地/网络搜索与证据核验**

Argo 是面向 AI agent 的开源搜索、网页抓取与证据核验引擎：按查询的领域与语言路由到学术、金融、代码、新闻等数百个源，无 API key 时回退到免 key 引擎，并对抓取的全文做可信度评分与数值交叉核验。以 MCP server、CLI 与 Skill 三种形式交付，可直接安装在 Claude Code、Codex、Cursor 等 agent 宿主中，提供 19 个 MCP 工具与 3 个子 Skill（含本地文件搜索 local-seek 与深度研究编排），输出面向 agent 上下文的紧凑格式以减少 token 消耗。需 Python 3.9+ 与 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨数百个源、18 种语言的统一搜索，无 key 时自动回退免 key 引擎
- --verify/--numverify 抓取全文并做可信度评分与数值交叉核验
- 19 个 MCP 工具 + 3 个 Skill，输出紧凑 agent 格式减少 token
- SSRF 防护、密钥脱敏、提示注入隔离等默认安全机制

## 适用场景

- 让编码 agent 在 Claude Code/Cursor 中检索代码与文档并核验出处
- 金融/学术主题的多源深度研究并产出带引用的结构化 dossier
- 用 local-seek 在本地笔记与代码库中做 BM25F 混合检索
- 无人值守 cron 任务中以配额限制模式做批量检索

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L33: **Argo** is an open-source **local + web search**, web-fetch, and evidence-verification engine **purpose-built for 
> L36: > - **Runs in**: XiaoDou (小豆), Grok bot, Claude Code, Codex, Cursor, WorkBuddy, Antigravity, DeepSeek Harness (DSH)
> L38: > - **Built for Agent Context**: Self-describing offline flags (`argo search --schema`), lossless compact `--yaml` 

## 星数曲线

```mermaid
xychart-beta
    title "taxueseek/argo 星数(近 15 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 264 --> 296
    line [266, 269, 270, 271, 281, 283, 284, 285, 286, 287, 291, 292, 293, 294, 294]
```

2026-11-15 266 → 2026-12-14 294（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `a72046d63e37` · [字段定义](../../DATASET.md)*
