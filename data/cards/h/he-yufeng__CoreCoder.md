# he-yufeng/CoreCoder

⭐ 2,013 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**供开发者阅读与 fork 的极简 AI 编程 agent（约千行 Python）**

以极简可读为目标的 AI 编程 agent：引擎约 2,655 行（整个包 31 个文件、7,235 行），用 while 循环加 8 个工具（bash、read_file、write_file、edit_file、glob、grep、todo_write、子 agent）实现完整 agent 回路，支持文件读写、shell 执行、三级上下文压缩、token 成本报告与本地花费上限，变更盘操作前需用户确认。默认说 OpenAI 兼容 API，两个环境变量切换提供商，可选 LiteLLM 后端路由上百个端点。定位是理解与 fork 的参考实现，非日常生产工具；附 8 篇双语解读文章。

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

- 完整可运行的 agent 回路：8 个工具、并行工具执行、三级上下文压缩
- 通过环境变量切换 OpenAI 兼容提供商，可选 LiteLLM 后端
- 计划模式（plan mode）、hooks、检查点与模型回退链
- 本地花费上限（CORECODER_MAX_COST_USD）与每次运行的 token/费用报告

## 适用场景

- 读懂 coding agent 的核心实现原理
- fork 出自己的定制编程 agent
- 以一次性 JSON 输出方式在脚本中运行 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: |What it's for|understand one, then fork your own|production coding assistant|terminal pair-programming|minimal GPT
> L37: And it really runs: reads and writes files, executes shell, spawns sub-agents, compacts context in three tiers, and
> L60: Give it a model and a key and it goes. It speaks the OpenAI-compatible API by default, and switching providers is u

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1978 --> 2016
    line [1981, 1982, 1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996, 1998, 2000, 2002, 2004, 2005, 2006, 2007, 2010, 2013]
```

2026-11-28 1,981 → 2026-12-27 2,013（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `edf5d7f6074a` · [字段定义](../../DATASET.md)*
