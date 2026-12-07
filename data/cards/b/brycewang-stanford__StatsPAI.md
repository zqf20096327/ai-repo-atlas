# brycewang-stanford/StatsPAI

⭐ 397 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**面向实证研究者的 Python 因果推断与计量经济学工具库**

StatsPAI 是一个 Python 库，提供 Stata/R 风格的因果推断与计量经济学工作流：回归、IV、高维固定效应、交错 DiD、断点回归、合成控制、匹配、双重机器学习等，以统一 API 调用。每个公开函数注册机器可读 schema，并通过内置 statspai-mcp 服务器暴露给 MCP 客户端；结果对象支持 .tidy()/.to_latex()/.to_agent_summary() 等输出。安装要求 Python 3.10–3.13，支持 Linux 与 macOS。各函数带有 validation_status 标记其数值校验程度，README 提示发表用途前查阅验证说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,708 个注册函数覆盖 92 个子模块，统一 API
- 每个函数带机器可读 schema，内置 statspai-mcp 服务器供 MCP 客户端调用
- Stata 风格 vce 语法、sp.stata() 运行既有 Stata 命令行，R/Stata 数值对齐校验
- 内置 14 个可离线加载的数据集，结果对象支持 LaTeX/docx/表格导出

## 适用场景

- 把原本在 Stata/R 中做的 DiD、RD、IV 等实证流程迁到 Python 完成
- 让 AI agent 通过 MCP 接口直接调用计量估计函数并获取结构化结果
- 教学场景下用内置数据集复现教科书例题并与 Stata 18 逐数对照
- 将既有 .do 文件或 R 代码翻译为 Python 等价调用并交叉核对结果

## 场景标签

 · 领域:科研/计量经济学与因果推断

## 证据(README 行号)

> L43: - Agent-native access: every public function is registered with a
> L45:  `sp.function_schema()`), and the bundled `statspai-mcp` server exposes the
> L24: StatsPAI is for empirical researchers who would normally jump between Stata, R,

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 344 --> 401
    line [348, 367, 371, 372, 374, 375, 376, 377, 378, 379, 385, 387, 388, 389, 391, 394, 395, 397, 397]
```

2026-11-07 348 → 2026-12-07 397（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fc0cfb189115` · [字段定义](../../DATASET.md)*
