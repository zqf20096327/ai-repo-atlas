# PromptPotter/prompt-potter-optimizer

⭐ 12 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/PromptPotter/prompt-potter-optimizer) · [官网](https://promptpotter.com/) · 个人维护

**面向开发者的 LLM 驱动提示词与管线参数优化器**

PromptPotter 以标注数据为输入，通过 LLM 提出候选版本、贝叶斯式淘汰赛（Posterior-of-Being-Best 剪枝）与三层搜索升级来同时调优提示词、模型与管线设置，输出 export.json 及每轮测量证据。提供 CLI、浏览器应用、REST API、嵌入式 Python 与 Claude Code 命令五种入口；内置 GEPA、CAPO、LEVI 作为同一评分器与预算下的对照优化器，并可作为 DSPy drop-in 优化器使用。限制：只调参数不改模型权重，需已知答案或外部 checker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单循环同时调优提示词、模型与管线设置，冻结任意部分
- Posterior-of-Being-Best 提前剪枝失利候选，节省调用费用
- GEPA、CAPO、LEVI 在同一评分器与预算下运行
- 支持 MCP 与 Claude Code /potter-run 启动并监督运行

## 适用场景

- 在标注数据上自动调优客服工单分类等管线提示词
- 作为 DSPy 的优化器替代 MIPROv2 或 GEPA
- 对 LangGraph/CrewAI/n8n/Dify 后端声明参数做统一调优
- 在同一评分器与预算下对比多种提示词优化器

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L1: An LLM-driven prompt optimizer for the whole pipeline
> L41: - ⚖️ **Runs the others too.** GEPA, CAPO and LEVI run inside it, under one grader and one budget.
> L110: PromptPotter belongs to the same family as GEPA, MIPROv2 and CAPO: an LLM proposes versions, a scorer ranks them, 

## 星数曲线

```mermaid
xychart-beta
    title "PromptPotter/prompt-potter-optimizer 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-09 11 → 2026-12-12 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c403feb9534a` · [字段定义](../../DATASET.md)*
