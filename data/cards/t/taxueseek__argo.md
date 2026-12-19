# taxueseek/argo

⭐ 294 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/taxueseek/argo) · 个人维护 · 中文 README

**给 AI agent 用的多引擎搜索与证据核验工具**

面向 AI agent 的本地+网页搜索、网页抓取与证据核验引擎，以 CLI、MCP 服务器和 Agent Skill 三种形态提供，可直接装入 Claude Code、Codex、Cursor、DeepSeek Harness 等宿主。按查询的领域与语言路由到学术、金融、代码等数百个来源，支持 18 种语言；无 API key 时回退到免密钥引擎。内置 argo-rank 排序库做 RRF 融合与证据评分，--verify 抓取全文打分，--numverify 做数字交叉核验，并默认启用 SSRF 防护、密钥脱敏与提示注入隔离。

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

- 无 key 可用的多引擎回退搜索，覆盖学术/金融/代码/新闻等领域路由
- 20 个 MCP 工具与 3 个 Agent Skill（argo、argo-wide-research、local-seek）
- --verify 全文证据评分与 --numverify 数字交叉核验
- 内置 local-seek 支持 BM25F+FTS5 本地笔记与代码搜索

## 适用场景

- 给 Claude Code/Cursor 等 agent 加装联网搜索与证据核验能力
- 生成带来源引用与质量门的深度研究档案（dossier）
- 检索本地笔记、Markdown 与代码库
- 无人值守批处理场景下按配额控制的搜索任务

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L33: **Argo** is an open-source **local + web search**, web-fetch, and evidence-verification engine **purpose-built for 
> L38: > - **Built for Agent Context**: Self-describing offline flags (`argo search --schema`), lossless compact `--yaml` 
> L36: > - **Runs in**: XiaoDou (小豆), Grok bot, Claude Code, Codex, Cursor, WorkBuddy, Antigravity, DeepSeek Harness (DSH)

## 星数曲线

```mermaid
xychart-beta
    title "taxueseek/argo 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 280 --> 296
    line [281, 283, 284, 285, 286, 287, 291, 292, 293, 294, 293, 295, 294, 294]
```

2026-11-20 281 → 2026-12-19 294（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8c98974e4aab` · [字段定义](../../DATASET.md)*
