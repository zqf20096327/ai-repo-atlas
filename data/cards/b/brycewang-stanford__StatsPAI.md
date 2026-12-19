# brycewang-stanford/StatsPAI

⭐ 398 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**供研究者与 AI agent 共用的因果推断/计量经济学 Python 工具包**

面向实证研究者的 Python 工具包：一个 `import statspai as sp` 覆盖回归、DiD、IV、断点回归、合成控制、双重机器学习等日常 Stata/R 工作流。人机共用同一 API，每个函数带机器可读 schema，并内置 MCP server 供 agent 直接调用。核心机制是研究协议（protocol）：估计前把分析设计写入文件、分步审批、可验证重跑一致性。限制：部分估计量仅有 API 稳定保证，无数值对齐声明，需查 validation_status。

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

- 研究协议机制：预先声明分析、审批节点、verify 命令核验记录完整性与可复现性
- 内置 statspai-mcp server，暴露估计器给 MCP 客户端；每个函数有机器可读 schema
- 提供 Stata/R 风格 API 与 sp.stata()/sp.from_stata() 命令翻译，29 个估计量标准误对标 Stata 18（1e-6 预算）
- 自带 15 个离线数据集，另按 SHA-256 校验拉取 5 个真实数据集

## 适用场景

- 让 coding agent 跑实证分析，同时用协议文件核查它做过的每一步
- 从 Stata/R 迁移到 Python 做因果推断，沿用熟悉的命令风格
- 经济学论文的稳健性检验与发表表格生成（LaTeX/docx 导出）

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L24: StatsPAI is an agent-native Python toolkit for empirical researchers. One `import statspai
> L29: machine-readable schema, and the bundled MCP server lets an agent call it
> L118: StatsPAI is not a promise that every Stata/R command is bit-for-bit identical.

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 374 --> 400
    line [376, 377, 378, 379, 385, 387, 388, 389, 391, 394, 395, 397, 398, 396, 397, 398, 398]
```

2026-11-20 376 → 2026-12-19 398（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e1c64bcc82ce` · [字段定义](../../DATASET.md)*
