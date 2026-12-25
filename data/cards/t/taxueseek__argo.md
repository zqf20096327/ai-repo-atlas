# taxueseek/argo

⭐ 298 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/taxueseek/argo) · 组织维护 · 中文 README

**面向 AI agent 的多引擎搜索与证据核验工具（MCP/CLI）**

开源的本地+网页搜索、网页抓取与证据核验引擎，专为 AI agent 构建。按查询的领域与语言路由到数百个来源（学术/金融/代码/新闻）并支持 18 种语言，无 API key 时回退到免密钥引擎；提供 --verify 全页取证、数值交叉核验、紧凑 token 输出与 15 个 MCP 工具。通过 MCP/Skill/CLI 形式接入 Claude Code、Codex、Cursor、DSH 等 agent 运行时；需要 Python 3.9+ 与 Node.js 18+。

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

- 免密钥引擎回退，API key 可选（DEEPSEEK/TAVILY/EXA 等）
- 按领域与语言的查询路由，覆盖学术/金融/代码等域
- --verify 与 --numverify 证据评分与数值核验
- --yaml/--agent 紧凑输出与 15 个 MCP 工具

## 适用场景

- 给 Claude Code/Codex 等 agent 接入统一网页搜索
- 学术/金融问题的多来源检索与引用核验
- 本地笔记与代码的混合检索（local-seek）
- 无人值守批处理场景下的配额受限搜索

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L33: **Argo** is an open-source **local + web search**, web-fetch, and evidence-verification engine **purpose-built for 
> L36: > - **Runs in**: XiaoDou (小豆), Grok bot, Claude Code, Codex, Cursor, WorkBuddy, Antigravity, DeepSeek Harness (DSH)
> L38: > - **Built for Agent Context**: Self-describing offline flags (`argo search --schema`), lossless compact `--yaml` 

## 星数曲线

```mermaid
xychart-beta
    title "taxueseek/argo 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 284 --> 299
    line [285, 286, 287, 291, 292, 293, 294, 293, 295, 294, 295, 296, 297, 298]
```

2026-11-26 285 → 2026-12-25 298（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bf6d9a89aeae` · [字段定义](../../DATASET.md)*
