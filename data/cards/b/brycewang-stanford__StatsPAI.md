# brycewang-stanford/StatsPAI

⭐ 399 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**面向实证研究者的 agent-native 计量经济学与因果推断 Python 工具包**

StatsPAI 是 Stanford REAP 团队维护、发表于 JOSS 的 Python 工具包，覆盖回归、DiD、IV、断点回归、合成控制与双重机器学习等 Stata/R 常规流程。人与 AI agent 调用同一套函数：每个函数提供机器可读 schema，并捆绑 statspai-mcp 服务器供 MCP 客户端调用。研究协议机制将分析设计先写入文本文件并记录每步估计，支持人工审批与 verify 复核。提供 Stata/R 对照表、29 个估计量与 Stata 18 的数值一致性与 validation_status 分级标注。支持 Python 3.10–3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个公开函数注册机器可读 schema，捆绑 statspai-mcp 服务器
- study protocol：估计前将设计写入文本文件，支持审批与 verify 可复核
- 与 Stata/R 的数值对照及 validation_status 证据分级
- 内置 15 个离线数据集，5 个真实数据集按 SHA-256 校验后缓存

## 适用场景

- 用 Python 复现 Stata/R 的计量分析流程
- 让 AI agent 执行实证分析并人工核验其估计过程
- 从 Stata/R 迁移到 Python 的新项目选择对照工具

## 场景标签

`数据分析` `Agent 框架` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L24: StatsPAI is an agent-native Python toolkit for empirical researchers. One `import statspai
> L29: machine-readable schema, and the bundled MCP server lets an agent call it
> L96:  `sp.function_schema()`), and the bundled `statspai-mcp` server exposes the

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 377 --> 401
    line [379, 385, 387, 388, 389, 391, 394, 395, 397, 398, 396, 397, 398, 399, 399]
```

2026-11-25 379 → 2026-12-24 399（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9c683246a179` · [字段定义](../../DATASET.md)*
