# NVIDIA/AutoFA

⭐ 1,063 · HTML · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/NVIDIA/AutoFA) · [官网](https://nvidia.github.io/AutoFA/) · 组织维护

**面向评测者的 agent 失败原因分析工具包**

AutoFA 读取已完成的评测运行结果（本地 NeMo Gym/Harbor 目录或远程 EvalRDL 运行），从两个方向解释 agent 失败：自底向上的失败发现（由 Claude Code/Codex 挖掘 trace 中反复出现的失败机制并生成可复用 Python 检测器）与自顶向下的固定分类法标注（区分模型故障与 harness 故障）。附带预检作弊筛查、效率指标对比、本地 failure library 仪表盘，支持 YAML 批处理与编码 agent 驱动。当前为研究预览版，无生产就绪承诺；发现结果由 AI agent 生成，需人工复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自底向上失败发现：挖掘 trace 生成带覆盖率与证据的可复用检测器
- 自顶向下分类法标注：每个失败 rollout 归入已知失败模式并引用事件
- 预检作弊筛查、效率指标（token/轮次/成本对比）与本地失败卡片库
- 可通过 Claude Code/Codex 等编码 agent 以技能方式驱动全流程

## 适用场景

- 分析 agent 评测日志中反复出现的失败机制
- 对失败 rollout 按固定分类法批量标注并区分模型与 harness 责任
- 筛查在评测中作弊（查答案或篡改评分器）的 rollout
- 对比正确与错误 rollout 的 token、上下文、轮次与成本差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: A reward tells you *that* an agent failed, not *why*. AutoFA is a toolkit for
> L103: LLM judges and LLM detectors use an OpenAI-compatible endpoint that you configure
> L146: > AutoFA is in research preview and is not yet ready for production use. Its code,

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/AutoFA 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1159
    line [94, 109, 113, 114, 119, 120, 121, 122, 123, 611, 844, 912, 941, 965, 983, 1012, 1021, 1029, 1035, 1042, 1058, 1063, 1063]
```

2026-12-03 94 → 2027-01-02 1,063（+969）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `663ab25a5804` · [字段定义](../../DATASET.md)*
