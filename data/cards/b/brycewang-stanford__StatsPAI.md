# brycewang-stanford/StatsPAI

⭐ 397 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**为实证研究者提供 Python 原生的因果推断与计量经济学工作台**

面向平时在 Stata、R 与 Python 之间切换的实证研究者，将常见计量与因果推断流程统一到一个 Python API：数据加载、模型估计、诊断、表格导出，并可交给 agent 或 notebook。核心机制包括 Stata/R 风格的函数入口与参数语法（vce 语法、margins/test/lincom）、结构化结果对象、机器可读的函数 schema，以及将估计器暴露给 MCP 客户端的 statspai-mcp 服务器。限制：README 明确说明并非所有命令与 Stata/R 逐位一致，每个函数带 validation_status 区分数值验证证据层级，发表用途需查阅 Validation 文档。pip 安装，支持 Python 3.10–3.13。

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

- 1,846 个注册函数、93 个子模块的统一 API，内置 14 个离线数据集
- 每个公开函数带机器可读 schema，statspai-mcp 服务器对接 MCP 客户端
- Stata vce() 语法兼容，29 个估计器的标准误与 Stata 18 按 1e-6 预算对齐
- 结果对象支持 .tidy()/.to_latex()/.to_docx()/.to_agent_summary() 导出

## 适用场景

- 将 Stata/R 的计量工作流迁移到 Python
- 让 AI agent 通过 MCP 调用因果推断估计器并读取结果
- 发表前核验估计器与 Stata/R 的数值一致性（validation_status）
- 教学场景下按教材代码逐例对照 Stata 18 结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L24: StatsPAI is for empirical researchers who would normally jump between Stata, R,
> L43: - Agent-native access: every public function is registered with a
> L45:  `sp.function_schema()`), and the bundled `statspai-mcp` server exposes the

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 17 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09"]
    y-axis "stars" 369 --> 399
    line [371, 372, 374, 375, 376, 377, 378, 379, 385, 387, 388, 389, 391, 394, 395, 397, 397]
```

2026-11-10 371 → 2026-12-09 397（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `55a76964be72` · [字段定义](../../DATASET.md)*
