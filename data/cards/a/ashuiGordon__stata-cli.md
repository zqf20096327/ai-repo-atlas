# ashuiGordon/stata-cli

⭐ 61 · Python · 推送 2026-10-28 · [GitHub](https://github.com/ashuiGordon/stata-cli) · [官网](https://ashuigordon.github.io/stata-cli/) · 个人维护 · 中文 README

**让 AI 编码代理运行 Stata 并返回 JSON 结果的 CLI**

基于 PyStata 的命令行工具，供 Codex、Claude Code、Cursor 等 AI 编码代理在终端运行 Stata 代码与 .do 文件。提供结构化 JSON 输出、退出码与 SKILL.md 定义，代理无需额外配置即可调用；支持数据查看、变量元数据、r()/e() 结果与矩阵读取、图形导出，并内置 57 个主题的 Stata 参考库。守护进程模式将启动时间从约 2-3 秒降至约 85 毫秒。需本机已安装 Stata 17+ 与 Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向 Agent 设计：JSON 输出、退出码与 SKILL.md 开箱即用
- 守护进程模式后台保持 PyStata 存活，支持并行会话
- 以 JSON 返回数据集、变量元数据、r()/e() 结果与矩阵
- 内置 57 主题技能库：语法、计量经济学、因果推断、社区包

## 适用场景

- 让 AI 编码代理代替我运行 .do 文件并读取计量结果
- 在命令行中以 JSON 形式检查数据集与回归输出
- 自动化因果推断分析流程并导出图形

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: An agent-native command-line interface for Stata via PyStata. Let Codex, Claude Code, Cursor, and other AI coding a
> L19: - **Agent-Native Design** — Structured JSON output, exit codes, and a SKILL.md definition out of the box — AI Agent

## 星数曲线

```mermaid
xychart-beta
    title "ashuiGordon/stata-cli 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-26", "2026-12-01"]
    y-axis "stars" 56 --> 62
    line [57, 58, 57, 58, 59, 60, 61, 61]
```

2026-10-29 57 → 2026-12-01 61（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c08b42f7a50b` · [字段定义](../../DATASET.md)*
