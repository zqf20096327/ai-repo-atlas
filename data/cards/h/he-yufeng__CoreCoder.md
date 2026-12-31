# he-yufeng/CoreCoder

⭐ 2,015 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**给想读懂并魔改 coding agent 的开发者的极简 Python 参考实现**

用 Python 实现的极简 coding agent：核心是围绕模型的 while 循环加八个工具（bash、文件读写、glob、grep、todo、子 agent），支持三级上下文压缩、子 agent 并发与依赖编排、计划模式与 hooks，改动性调用先征求用户同意。支持 OpenAI、DeepSeek、Ollama 等任意 LLM 后端（环境变量切换）。定位为源码阅读教材：附 8 篇中英双语文章讲解每行代码的设计决策，鼓励用户 fork 出自己的 agent，自述不是与生产级 agent 竞争的产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引擎 2,701 行、全包 7,419 行纯 Python，可在一下午通读
- 八个内置工具 + 可选 MCP 工具扩展
- 三级上下文压缩（50%/70%/90% 分档触发）
- 1-8 个子 agent 并发，支持 depends_on 顺序分支

## 适用场景

- 想从源码理解 coding agent 内部机制时逐行阅读
- fork 一份定制成自己的编码 agent
- 作为库用 Agent/LLM 类构建自己的工作流

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L33: Strip a coding agent down and the core is a `while` loop around a model, plus a few tools that let it act. The hard
> L27: |What it's for|understand one, then fork your own|production coding assistant|terminal pair-programming|minimal GPT
> L48: `pip install corecoder` also works. Give it a model and a key; providers are usually just two environment variables

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1982 --> 2018
    line [1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996, 1998, 2000, 2002, 2004, 2005, 2006, 2007, 2010, 2013, 2015, 2014, 2015]
```

2026-12-02 1,985 → 2026-12-31 2,015（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `139f08cf962a` · [字段定义](../../DATASET.md)*
