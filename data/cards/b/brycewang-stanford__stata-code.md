# brycewang-stanford/stata-code

⭐ 66 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/brycewang-stanford/stata-code) · [官网](https://pypi.org/project/stata-code/) · 组织维护 · 中文 README

**给实证研究者的 Stata 智能体桥接器，从 LLM 客户端跑计量分析**

一个 Python 核心加多种前端入口的 Stata 桥接工具：通过 MCP server、Jupyter kernel、VS Code 扩展和终端 CLI 四种方式运行 Stata 代码，返回统一的省 token 结构化结果格式。面向实证经济学家，随包提供 DiD/IV/RDD/出版级表格等工作流 prompts 与 recipe 库，并配合 StatsPAI 做跨栈交叉验证。要求 Python 3.10+ 与 Stata 13+（pystata 或 console 后端），含命令安全护栏与可选的 agent 修复重跑循环。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个 Python core 支持 MCP server、Jupyter kernel、VS Code 扩展、CLI 四种入口
- 统一结构化省 token 结果格式：typed errors、原生 r()/e()、log/graph refs
- 支持 Stata 17+（pystata）或 Stata 13+（console 后端），同一 schema
- 默认拦截 shell/删除类命令的安全护栏，面向无人值守 agent

## 适用场景

- 在 Claude Code 对话里跑 DiD/IV/RDD 并输出 esttab 出版级表格
- 在 Jupyter notebook 中写 Stata 命令并内联渲染日志与图形
- 为闭源或商业集成寻找 MIT 许可的 Stata agent 工具
- 把同一模型估计在 Stata 与 Python 两套实现上交叉核对

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L29: `stata-code` 让你可以从现代开发环境中驱动 Stata：LLM 智能体（Claude Code、Cursor、Claude Desktop）、Jupyter notebook，或 VS Code 编辑器。它们共享同一个
> L31: **面向实证经济学家。** 用自然语言驱动 Stata：**一次对话里跑完 DiD、IV、RDD 和出版级 `esttab` 表**——再把每个估计在 Stata 与 Python 两套实现上交叉核对，只采信结果一致的那一个（Cu
> L25:  stata-code: agent-native Stata bridge — one Python core, multiple frontends (Jupyter kernel, MCP server, VS Code e

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/stata-code 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-19", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 51 --> 67
    line [52, 55, 56, 57, 62, 65, 66, 66]
```

2026-11-06 52 → 2026-12-06 66（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7bab21c85b5a` · [字段定义](../../DATASET.md)*
