# laban254/insight-orchestra

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/laban254/insight-orchestra) · [官网](https://insight-orchestra.vercel.app/) · 个人维护

**自托管的 AI 数据分析应用：自然语言查询数据并生成图表**

可自托管的开源 AI 数据分析师：上传 CSV/TSV/Excel/JSON/Parquet 文件或连接 PostgreSQL/MySQL/SQLite/DuckDB 数据库后，五阶段多智能体流水线清洗数据、生成证据支撑的假设、经 LLM 评分辩论选出最优、生成 Plotly 图表，随后可用自然语言追问（生成 pandas 代码在受限沙箱执行或只读 SQL）。支持 OpenAI/Anthropic/DeepSeek/Ollama 四种提供方，SSE 实时进度，Docker 一键部署，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五智能体流水线：数据清洗→假设生成→LLM 辩论评分→可视化→总结
- NLQ agent 生成 pandas 代码在 RestrictedPython 沙箱执行，或对数据库运行只读 SQL
- 支持 Ollama 本地运行，数据不出本机；提供方可在运行时切换
- 带 50 题评估基准与 43 个 Python/36 个 SQL 沙箱逃逸测试

## 适用场景

- 把自己的数据文件拖进去自动得到洞察报告和图表
- 连接数据库后用自然语言直接提问做查询
- 内网环境用 Ollama 本地模型分析敏感数据

## 场景标签

`数据分析` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A self-hosted AI data analyst. Point it at a file or a database and a pipeline of specialist
> L35: Insight Orchestra is an **open-source AI data analyst you can self-host** — think Julius AI or ChatGPT's data analy
> L146: - **Four LLM Providers** — OpenAI, Anthropic, DeepSeek, or Ollama (any locally-hosted model); switch provider/mode

## 星数曲线

```mermaid
xychart-beta
    title "laban254/insight-orchestra 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3c7e54ed239a` · [字段定义](../../DATASET.md)*
