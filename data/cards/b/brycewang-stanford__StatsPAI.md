# brycewang-stanford/StatsPAI

⭐ 397 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/brycewang-stanford/StatsPAI) · [官网](https://brycewang-stanford.github.io/StatsPAI/) · 组织维护 · 中文 README

**给实证研究者的 Python 因果推断/计量经济学库，Agent 可直接调用**

面向原本在 Stata、R、Python 之间切换的实证研究者，将常见计量与因果推断流程（OLS、IV、高维固定效应、交错 DiD、RD、合成控制、匹配、DML 等）收拢到统一 Python API。每个公开函数注册机器可读 schema，并提供 statspai-mcp 服务器供 MCP 客户端调用；结果对象支持 .tidy()、.to_latex()、.to_agent_summary() 等输出。README 声明并非所有估计量都与 Stata/R 数值对齐，函数带有 validation_status 区分证据等级。安装仅支持 Linux/macOS 的 Python 3.10–3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个公开函数提供机器可读 schema，附 statspai-mcp 服务器供 MCP 客户端访问
- 兼容 Stata 命令惯例（vce=、test/lincom/margins）与 sp.stata() 直接运行 Stata 命令行
- 内置 14 个离线数据集，1,692 个注册函数分布于 92 个子模块
- 函数带 validation_status 标注数值对齐证据等级

## 适用场景

- 用 Python 完成 Stata/R 风格的回归、IV、DiD、RD 等实证分析
- 让 Agent 通过 MCP 直接调用计量估计器并读取结构化结果
- 将现有 Stata .do 代码翻译为 Python 并交叉核对结果
- 需要导出 LaTeX/DOCX 出版表格的论文工作流

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L24: StatsPAI is for empirical researchers who would normally jump between Stata, R,
> L45:  `sp.function_schema()`), and the bundled `statspai-mcp` server exposes the
> L46:  estimators to MCP clients such as Claude Code, Claude Desktop, and Cursor.

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/StatsPAI 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 344 --> 401
    line [362, 348, 367, 371, 372, 374, 375, 376, 377, 378, 379, 385, 387, 388, 389, 391, 394, 395, 397]
```

2026-11-02 362 → 2026-12-05 397（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `47d1296dc725` · [字段定义](../../DATASET.md)*
