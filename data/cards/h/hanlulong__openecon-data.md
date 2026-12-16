# hanlulong/openecon-data

⭐ 102 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/hanlulong/openecon-data) · [官网](https://openecon.ai) · 个人维护 · 中文 README

**给 AI agent 提供经济数据的 MCP 服务器与自然语言查询 Web 应用**

聚合 FRED、World Bank、IMF、Eurostat 等 11 个数据源、33 万+ 指标，通过 MCP server 向 Claude Code、Codex 等 agent 提供带来源 URL 的经济数据，另提供 Web UI 与 HTTP API。流程为 LLM 解析自然语言意图、语义路由选择数据源与指标序列、从官方 API 取数后返回图表或结构化数据，支持多轮对话、多国对比、CSV/JSON/DTA/Python 代码导出。自托管需 OPENROUTER_API_KEY（或配置本地模型）、JWT_SECRET、Python 3.10+ 与 Node.js 18+；Pro Mode 默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个数据源、330K+ 索引指标的 MCP server（SSE transport）
- 自然语言查询：LLM 解析意图并语义路由到对应数据源
- 多轮对话与 G7/BRICS/EU 等国家组自动展开
- 每条结果附来源 URL，支持 CSV/JSON/DTA/Python 导出

## 适用场景

- 为 MCP 兼容的 agent 添加可验证的经济数据能力
- 研究者不写 API 代码快速拉取论文数据
- 政策分析师一句话做多国宏观对比
- 记者对照官方数据源核查经济说法

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L6:  330K indicators from FRED, World Bank, IMF, Eurostat, and 7 more sources — one MCP command away.
> L198: **MCP Server** — First-class Model Context Protocol support. Give Claude Code, Codex, or any MCP-compatible agent 

## 星数曲线

```mermaid
xychart-beta
    title "hanlulong/openecon-data 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16"]
    y-axis "stars" 91 --> 103
    line [92, 93, 94, 95, 96, 97, 98, 99, 100, 101, 102, 102]
```

2026-11-17 92 → 2026-12-16 102（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `805c99d8c981` · [字段定义](../../DATASET.md)*
