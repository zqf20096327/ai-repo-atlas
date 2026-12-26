# xiyangsuna/commercepilot

⭐ 4 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/xiyangsuna/commercepilot) · [官网](https://xiyangsuna.github.io/commercepilot/) · 个人维护 · 中文 README

**给单商家开店运营的多智能体分析产品**

由 10 个 Agent 组成的电商运营分析系统，围绕选品决策、上架物料、客服处理、热点日报、经营复盘五件闭环工作产出带证据链与置信度的结论；数据不足时拒绝结论并列明缺失项。核心推理为自主循环 Agent（规划→取证→反思→补查→结论），LangGraph 作编排骨架，配步数/成本/证据增量/Critic 门禁四道约束。前端 React 双入口（运营端+管理后台），后端 FastAPI，数据面默认 SQLite、可切 PostgreSQL+pgvector。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自主循环 Agent 引擎：规划→工具取证→反思→补查→结论，带四道缰绳
- 证据先行：每条断言引用证据 ID，置信度加权计算、禁止 LLM 自报
- 模型预设覆盖 27 家（OpenAI/Anthropic/Gemini/DeepSeek/Ollama 等）
- 选品/物料/客服/热点/复盘五大日常闭环，三道人工审批门

## 适用场景

- 开店选品时基于真实价格与利润测算做 Go/No-Go 决策
- 生成上架标题/卖点/详情文案并经广告法护栏与人工编辑
- 批量处理客服工单生成草稿并统计真实 SLA
- 经营复盘验证选品结论命中率并归因利润偏差

## 场景标签

`多智能体` `AI 写作` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L15: CommercePilot 是给**单商家自用开店运营**的多智能体分析产品：一个由
> L40: - **证据先行的深度分析**：任务理解 → 调查计划 → 取证 → 多专家分析 →
> L49: - **五大日常闭环**：选品（真实价格→五维评分→利润测算→做/不做）、

## 星数曲线

```mermaid
xychart-beta
    title "xiyangsuna/commercepilot 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `7fb6126ab2d2` · [字段定义](../../DATASET.md)*
