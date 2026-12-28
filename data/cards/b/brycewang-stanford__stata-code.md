# brycewang-stanford/stata-code

⭐ 69 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/brycewang-stanford/stata-code) · [官网](https://pypi.org/project/stata-code/) · 组织维护 · 中文 README

**让 LLM agent 与实证研究者从多前端驱动 Stata 跑计量分析的桥接器**

一个 Python 核心配多种前端（MCP server、Jupyter kernel、VS Code 扩展、终端 CLI），用于从 Claude Code、Cursor、Claude Desktop、Notebook 或编辑器会话中驱动 Stata。面向实证经济学研究者：用自然语言运行 DiD、IV、RDD 并导出 esttab 表格，所有前端共享同一结构化结果 schema（typed errors、r()/e() 引用）。支持 Stata 17+（pystata）与 Stata 13+（console 后端，无需 pystata），提供零 Python 独立二进制与无人值守 agent 的命令安全守卫，可用 StatsPAI 做跨包交叉验证。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套 token-economy 结构化结果 schema 贯通 MCP、Jupyter、VS Code、CLI 四种前端
- 双后端：pystata（Stata 17+）或 console 后端（Stata 13+，无需 pystata）
- typed error 字段支持可选择的 agent 修复重跑循环（opt-in）
- 会话 daemon 支持跨调用保留 Stata 会话状态，30 分钟空闲自动退出

## 适用场景

- 用自然语言在 Claude Code 中跑 DiD/IV/RDD 并生成出版级表格
- 在 Jupyter Notebook 中以 Stata kernel 内联渲染日志与图表
- 在 CI 或脚本中对 .do 文件做结构化运行与静态 lint
- 跨 Stata 与 Python 双栈交叉验证同一估计结果

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L27: > Agent-native Stata bridge — **one Python core, multiple frontends**: an MIT-licensed MCP server for Stata, a Jupy
> L47: **Why `stata-code`:** MIT-licensed · ships as an MCP server, a bundled agent skill, a Jupyter kernel, a VS Code ext
> L92: Requirements: **Python 3.10+**, plus either **Stata 17+** (using the `pystata`

## 星数曲线

```mermaid
xychart-beta
    title "brycewang-stanford/stata-code 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-27", "2026-12-28"]
    y-axis "stars" 55 --> 70
    line [56, 57, 62, 65, 66, 67, 68, 67, 68, 69, 69]
```

2026-11-29 56 → 2026-12-28 69（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b6cd4ccc5dc9` · [字段定义](../../DATASET.md)*
