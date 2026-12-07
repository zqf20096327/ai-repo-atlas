# kbhujbal/AlphaAnalyst-open-source-autonomous-equity-research-agent

⭐ 54 · Python · Apache-2.0 · 推送 2026-11-13 · [GitHub](https://github.com/kbhujbal/AlphaAnalyst-open-source-autonomous-equity-research-agent) · 个人维护

**美股研究助手：输入股票代码生成带引用的研报备忘录**

实验性美股股权研究助手，输入股票代码后收集 SEC 文件、市场数据、新闻与财报电话会议记录，由多 agent LLM 流水线（经 LiteLLM 调用 Anthropic 与 OpenAI 模型）起草带来源引用的研究备忘录，含简化 DCF 估值与同业比较。核心机制包括不可变财务观察存储（pgvector RAG 检索）、claim 级来源精确匹配校验。要求分析师复核；报告状态分 complete/partial/failed，24 小时后从 Redis 过期；README 明确不认证来源正确性与投资表现。技术栈为 FastAPI + Next.js + PostgreSQL/pgvector。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 流水线经 LiteLLM 调用模型并生成备忘录综合
- claim 级校验：精确来源匹配与保留财务观察的一致性检查
- 不可变财务观察存储：度量、单位、币种、日期与来源哈希记录
- 报告状态机与警告机制（complete/partial/failed、覆盖缺口提示）

## 适用场景

- 输入美股代码生成带引用的研究备忘录初稿
- 跟踪某公司 SEC 文件、新闻与财报记录并做交叉校验
- 本地开发环境下离线查看固定样例报告界面

## 场景标签

`多智能体` `RAG` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L3: AlphaAnalyst is an experimental US equity research assistant. It collects filings,
> L148: - `backend/src/agents`: specialist findings and memo synthesis through LiteLLM.
> L151: - `backend/src/api`: FastAPI contracts and job/report endpoints.

## 星数曲线

```mermaid
xychart-beta
    title "kbhujbal/AlphaAnalyst-open-source-autonomous-equity-research-agent 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-07"]
    y-axis "stars" 49 --> 55
    line [50, 51, 52, 53, 54, 54]
```

2026-11-07 50 → 2026-12-07 54（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0ec6c4b94347` · [字段定义](../../DATASET.md)*
