# NVIDIA/auto-ontology-eval

⭐ 229 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/NVIDIA/auto-ontology-eval) · 组织维护

**衡量 Auto-Ontology 对 text-to-SQL 准确率提升的评测工具包**

以对照实验方式评测 Auto-Ontology 本体对 text-to-SQL 准确率的贡献：同一模型分 control（仅 schema）与 treatment（经本体检索）两臂作答，用确定性 SQL 执行校验器对两臂与 gold SQL 对比打分，输出准确率差值及被修复/被破坏的问题清单。覆盖 BIRD、BEAVER、FDABench-Lite 等 5 个数据集，支持多轮对话基准与自定义数据集接入，运行依赖 NeMo Gym 与带 pgvector 的 Postgres。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- control/treatment 双臂对照设计，确定性执行校验，无 LLM judge
- 支持 BIRD、BEAVER、FDABench-Lite、WWI、BIRD-Interact 等基准
- 支持自定义数据集接入与多轮对话类基准（rubric judge）
- 健康计数器与限流检测，超 5% 无输出时 withheld 主指标

## 适用场景

- 量化本体/上下文增强对 text-to-SQL 准确率的实际增益
- 在企业自有数据库与问题上建立可复现的评测基线
- 定位模型答错的题目并分析两臂差异来源

## 场景标签

`数据分析` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L14: A trustworthy accuracy number needs a control. The eval asks one question: how
> L29: 3. **Benchmark.** Run every question through two arms on
> L47: is deterministic, with no LLM judge.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/auto-ontology-eval 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 0 --> 247
    line [14, 122, 150, 154, 162, 167, 172, 174, 178, 181, 183, 184, 191, 192, 197, 199, 201, 203, 212, 216, 222, 223, 225, 226, 226]
```

2026-11-02 14 → 2026-12-08 226（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `2a75e69eda73` · [字段定义](../../DATASET.md)*
