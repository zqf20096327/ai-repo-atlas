# he-yufeng/CoreCoder

⭐ 2,014 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**极简 Python 编码 agent 教学引擎：读懂原理后自行分叉**

以约 2,655 行引擎（全包 31 文件 7,271 行纯 Python）实现编码 agent 的最小核心：模型循环加八个工具（bash、文件读写、glob、grep、todo、子 agent），支持三级上下文压缩、计划模式、变更前确认、token 与费用统计、MCP 扩展及工作区技能。面向想理解编码 agent 内部机制的开发者，配套中英双语八篇源码解读文章，并明确自身定位为学习底座而非与生产级工具竞争的产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 引擎 2,655 行纯 Python，可一次性通读并断点修改
- 八个内置工具加可选 MCP 工具扩展
- 三级上下文压缩（50%/70%/90% 阈值逐级处理）
- 提供 PyPI 包、源码安装及 Python 库调用方式

## 适用场景

- 理解编码 agent 的内部实现原理后自行分叉开发
- 在本地通过 CLI 交互式或一次性模式执行编码任务
- 通过 DeepSeek 或本地 Ollama 等自定义后端接入模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: |What it's for|understand one, then fork your own|production coding assistant|terminal pair-programming|minimal GPT
> L33: Strip a coding agent down and the core is a `while` loop around a model, plus a few tools that let it act. The hard

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1979 --> 2018
    line [1982, 1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996, 1998, 2000, 2002, 2004, 2005, 2006, 2007, 2010, 2013, 2015, 2014]
```

2026-12-01 1,982 → 2026-12-30 2,014（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c928b4429a23` · [字段定义](../../DATASET.md)*
