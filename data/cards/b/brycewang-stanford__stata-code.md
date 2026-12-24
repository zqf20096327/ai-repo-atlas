# brycewang-stanford/stata-code

⭐ 68 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/brycewang-stanford/stata-code) · [官网](https://pypi.org/project/stata-code/) · 组织维护

**面向实证经济学研究者的 Stata 智能体桥接工具**

stata-code 提供一个 Python 核心和多种前端（MCP server、Jupyter kernel、VS Code 扩展、终端 CLI），让用户从 Claude Code、Jupyter、VS Code 等环境中驱动 Stata。它写入并执行 do-file，返回结构化、面向 agent 的结果 schema（类型化错误、原生 r()/e()），内置 DiD、IV、RDD、出版级表格导出等一次性 MCP 工作流，并支持通过 StatsPAI 做跨栈交叉验证。运行需本地安装 Stata 13+（console 后端）或 17+（pystata 后端），采用 MIT 许可，另提供免 Python 的独立二进制与默认命令安全护栏。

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

- 一个 Python 核心、四个前端：MCP server、Jupyter kernel、VS Code 扩展、终端 CLI
- 统一省 token 的结构化结果 schema（类型化错误、原生 r()/e()）
- 双后端：pystata（Stata 17+）或 console 后端（Stata 13+，无需 pystata）
- 内置 did_event_study、iv_2sls、rdd、publication_table、cross_validate_did 等 MCP 工作流

## 适用场景

- 在 Claude Code 中用自然语言跑 DiD/IV/RDD 并导出 esttab 表格
- 在 Jupyter notebook 里以 Stata kernel 运行计量代码并内联渲染图表
- 让 agent 在失败时按类型化错误信息修复 do-file 并重跑
- 用 StatsPAI 交叉验证 Stata 与 Python 两套栈的估计结果是否一致

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L27: > Agent-native Stata bridge — **one Python core, multiple frontends**: an MIT-licensed MCP server for Stata, a Jupy
> L29: `stata-code` lets you drive Stata from modern environments: an LLM agent (Claude Code, Cursor, Claude Desktop), a J
> L90: Requirements: **Python 3.10+**, plus either **Stata 17+** (using the `pystata`

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/stata-code 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 55 --> 69
    line [56, 57, 62, 65, 66, 67, 68, 67, 68, 68]
```

2026-11-25 56 → 2026-12-24 68（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `de3e37912c14` · [字段定义](../../DATASET.md)*
