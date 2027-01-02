# Gitmaxd/field-theory-ui

⭐ 26 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Gitmaxd/field-theory-ui) · 个人维护

**本地优先的 X/Twitter 书签探索仪表盘，带自然语言问答**

基于 fieldtheory CLI 同步数据的本地 Web 界面，用于浏览个人 X/Twitter 书签：提供全量 KPI 仪表盘、全文搜索、作者分析、时间序列、GitHub 仓库提取等 7 个视图，数据存于本地 SQLite（FTS5 全文索引），不依赖云端。Chat 视图以自然语言查询书签：标准模式无需 API key（走 Claude Code CLI/Codex CLI 或内置模式匹配）；Pro 模式由 LangChain ReAct agent 驱动，支持工具调用、流式输出与 OpenUI 交互式仪表盘，需配置 Anthropic/OpenAI key。依赖 Node.js v20+ 与 fieldtheory CLI v1.2.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个分析视图：仪表盘、全文搜索、作者网络、时间序列、GitHub 仓库等
- 标准模式无需 API key，Pro 模式 LangChain ReAct agent 最多链式调用 8 次工具
- execute_sql 沙箱只读 SQL 工具（SELECT-only 校验、自动 LIMIT 注入）
- 本地运行、零云端依赖，start.sh 启动并生成局域网二维码

## 适用场景

- 本地检索和浏览自己积累的数千条 Twitter 书签
- 用自然语言生成书签数据的统计仪表盘
- 分析自己兴趣随时间的演变和收藏的 GitHub 仓库

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Local-first web interface for exploring your X/Twitter bookmarks. Built on the fieldtheory CLI.
> L5: **Read-only** · **Zero cloud** · **Dark mode**
> L44: Works out of the box with no API keys. Uses Claude Code CLI, Codex CLI, or built-in pattern matching (first availab

## 星数曲线

```mermaid
xychart-beta
    title "Gitmaxd/field-theory-ui 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-03 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5f62436e9d39` · [字段定义](../../DATASET.md)*
