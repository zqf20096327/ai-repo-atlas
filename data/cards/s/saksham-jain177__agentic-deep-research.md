# saksham-jain177/agentic-deep-research

⭐ 12 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/saksham-jain177/agentic-deep-research) · [官网](https://deep-research-ai-agent.streamlit.app/) · 个人维护

**双 Agent 深度研究工具：联网检索并生成带引用评分的报告**

自动化研究工作流的工具：Tavily 检索来源（并行变体查询+交叉编码器重排、过滤社媒域名），ChromaDB 缓存，将来源蒸馏为证据表后由 LLM 分节起草结构化报告；内置 LLM-as-a-Judge 验证（supported/partially_supported/unsupported）、冲突证据标注、40-query 金标集评测与 PR 回放。提供 Streamlit 网页、CLI 与 MCP 服务器三种入口，支持成本上限与 mock 离线演示。需 Tavily 与 OpenRouter 的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引用三级评分：链接可达→页面切题→页面支撑该声明
- 40-query 金标集评测含 abstention 与消融/校准工具
- 分节重试与模型回退链，成本上限 MAX_RUN_COST_USD
- MCP 服务器使 Claude Desktop/Cursor 可将其作为工具调用

## 适用场景

- 围绕任一主题自动生成带引用的结构化研究报告
- 导出 PDF/Word/Markdown/BibTeX 格式的文献综述
- 让本地 agent 通过 MCP 发起研究任务并读取报告
- 无 API key 时用 --mock 体验流程

## 场景标签

`科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Generate comprehensive research reports on any topic using AI-powered web search and synthesis.
> L26: This tool automates the research workflow:
> L158: |`deep_research(query, deep, target_word_count, mock, out)`|Runs the pipeline and returns the full Markdown report

## 星数曲线

```mermaid
xychart-beta
    title "saksham-jain177/agentic-deep-research 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-01 12 → 2026-12-31 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `15dcd5b233cb` · [字段定义](../../DATASET.md)*
