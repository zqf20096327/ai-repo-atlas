# brycewang-stanford/StatsPAI

⭐ 397 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**面向实证研究者与 AI Agent 的 Python 因果推断/计量库**

StatsPAI 是 Stanford REAP 团队维护、经 JOSS 发表的 Python 库，将 Stata/R 常用计量与因果推断工作流（OLS、IV、高维固定效应、错时 DiD、RD、合成控制、PSM、DML 等）纳入统一 Python API，输出 .tidy()/.to_latex()/.to_agent_summary() 等结构化结果。全部公开函数带机器可读 schema，并通过 statspai-mcp server 暴露给 MCP 客户端；附带 14 个离线数据集。限制：README 明确说明数值证据 uneven，各函数以 validation_status 标注是否经 Stata/R 数值对齐校验。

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

- 2,266 个注册函数、98 个子模块，覆盖 Stata/R 常用计量工作流
- 每个函数带机器可读 schema 与 validation_status（certified/validated/API-stable）
- statspai-mcp server 将估计器暴露给 MCP 客户端
- 内置 14 个离线数据集；29 个估计器的标准误与 Stata 18 按 1e-6 预算对齐

## 适用场景

- 把 Stata/R 回归、DiD、RD 分析迁移到 Python
- 让 AI Agent 通过 MCP 调用计量估计函数
- 把现有 Stata do 文件命令行翻译为 Python 调用
- 教学场景中用附带数据集演示因果推断方法

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L24: StatsPAI is for empirical researchers who would normally jump between Stata, R,
> L43: - Agent-native access: every public function is registered with a
> L45:  `sp.function_schema()`), and the bundled `statspai-mcp` server exposes the

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 373 --> 400
    line [375, 376, 377, 378, 379, 385, 387, 388, 389, 391, 394, 395, 397, 398, 396, 397]
```

2026-11-18 375 → 2026-12-17 397（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `237f8983d475` · [字段定义](../../DATASET.md)*
