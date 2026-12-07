# brycewang-stanford/stata-code

⭐ 66 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/brycewang-stanford/stata-code) · [官网](https://pypi.org/project/stata-code/) · 组织维护 · 中文 README

**给实证研究者：让 LLM 智能体直接驱动 Stata 跑计量与出版级表格**

一个 Python 核心、多前端入口的 Stata 桥接工具：以 MCP server、agent skill、Jupyter kernel、VS Code 扩展和 CLI 五种方式接入 Claude Code/Cursor/Claude Desktop 等，统一返回省 token 的结构化 RunResult（typed errors、原生 r()/e()）。面向实证经济学家，提供 DiD/IV/RDD 一键 MCP prompts 与 recipe 库，配合 StatsPAI 在 Stata 与 Python 两套实现间交叉验证。要求 Python 3.10+ 与本机 Stata 17+（pystata）或 13+（console 后端）；面向无人值守 agent 有默认命令安全护栏，自动修复循环为 opt-in。MIT 许可。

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

- 一个 Python 核心，五类前端：MCP server、agent skill、Jupyter kernel、VS Code 扩展、CLI
- 统一省 token 的结构化结果格式（typed errors、r()/e()、log/graph refs）
- 支持 Stata 17+（pystata）或 Stata 13+（console 后端），返回同一 schema
- 面向无人值守 agent 的命令安全护栏与 opt-in 修复重跑循环

## 适用场景

- 在 Claude Code 里用自然语言跑 DiD/IV/RDD 并生成 esttab 出版级表格
- 在 Jupyter notebook 中以 Stata kernel 运行命令并内联渲染图形日志
- 用 StatsPAI 跨栈交叉验证同一估计结果的一致性
- 通过 CLI 把 Stata 运行接进 CI 与自动改错循环

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L27: > 面向 LLM 智能体的 Stata 桥接工具 —— **一个 Python 核心，多种前端入口**。
> L45: **为什么选 `stata-code`：** MIT 许可证 · 同时提供 MCP server、内置 agent skill、Jupyter kernel、VS Code 扩展 **和** 终端命令行（`stata-code r
> L235: `pip install "stata-code[mcp]"` 之后，`stata-code-mcp` 会出现在你的 `PATH` 中。可以接到 Claude Code、Cursor、Claude Desktop 等任何兼容 M

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/stata-code 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 51 --> 67
    line [52, 55, 56, 57, 62, 65, 66, 66]
```

2026-11-07 52 → 2026-12-07 66（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `08af90ac46e3` · [字段定义](../../DATASET.md)*
