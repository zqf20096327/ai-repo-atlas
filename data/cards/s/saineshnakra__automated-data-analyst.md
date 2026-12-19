# saineshnakra/automated-data-analyst

⭐ 36 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/saineshnakra/automated-data-analyst) · [官网](https://automated-data-analyst.streamlit.app/) · 个人维护 · 中文 README

**为 LLM 提供数据计算与数值核验的 Python 工具库**

ADA 是供语言模型调用的数学工具集：读取 CSV/Excel，用 pandas、SciPy、statsmodels 计算数值并给出算式与所用数据行，无法回答时给出拒绝理由；也可核验关于数据的数字陈述（verified/unverified）。提供 Python 包、命令行、MCP server、函数调用工具定义及 Claude Code/Codex 技能安装方式。支持求解方程与精确分数运算。限制：三表以上连接、部分列类型识别等场景尚不支持。作者声明为个人项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个函数调用工具：ask、核验陈述、scan、compute，任何支持 function calling 的模型可用
- 数值核验返回 verified/unverified 及理由与算式、所依据的数据行
- MCP server 可接入 LM Studio、Jan、Claude Desktop、Cursor、VS Code、Cline 等应用
- 在 GSM8K/GSM-Hard 上对 13 个本地模型做算术检查并公布基准分数

## 适用场景

- 让本地小模型对话分析 CSV 数据而不自行心算
- 核验报告或回答中关于数据的数字陈述
- 在 Claude Code/Codex 中安装技能让助手调用 ADA 计算
- 通过 MCP 在桌面 AI 应用中接入数据计算工具

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L28: answer. ADA is a Python package, a command line and a set of tool
> L29: definitions any model with function calling can use.
> L72: tools.definitions()                    # four tools for function calling: ask, check a claim, scan, compute

## 星数曲线

```mermaid
xychart-beta
    title "saineshnakra/automated-data-analyst 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-20 36 → 2026-12-19 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6ea8fb9cebe3` · [字段定义](../../DATASET.md)*
