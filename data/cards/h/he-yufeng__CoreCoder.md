# he-yufeng/CoreCoder

⭐ 2,014 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**约千行级可读的极简编码 agent，供学习与 fork**

以极简 Python 实现的编码 agent，核心引擎约 2,694 行、全包 7,390 行，定位为通过阅读源码理解编码 agent 原理的可运行参考。提供 agent 循环、模型接口、上下文压缩、八种工具、子 agent、会话、MCP、plan mode 与 hooks；变更加写前需用户确认。通过环境变量对接 OpenAI/DeepSeek/Ollama 等提供方，可作 REPL、一次性命令或 Python 库使用。README 强调其非生产级助手定位，而是学习基础，配套 8 篇中英双语源码解读文章。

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

- 核心引擎约 2,694 行纯 Python，全部源码可在一下午读完
- 八种工具（bash/读写文件/edit_file/glob/grep/todo/子 agent）与三级上下文压缩
- 通过环境变量对接 OpenAI、DeepSeek、本地 Ollama 等，含 fallback 链与花费上限
- 可作库使用（from corecoder import Agent, LLM），支持 MCP 扩展工具

## 适用场景

- 想理解编码 agent 内部实现原理并从源码学习
- 以它为起点 fork 出自己的编码 agent
- 在终端用一次性命令让模型完成代码修改或代码评审

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L33: Strip a coding agent down and the core is a `while` loop around a model, plus a few tools that let it act. The hard
> L35: The engine (loop, model interface, context, tools, sessions) is 2,694 lines once you drop blank lines and comments.
> L55: |Local Ollama|`OPENAI_API_KEY=ollama OPENAI_BASE_URL=http://localhost:11434/v1 CORECODER_MODEL=qwen2.5-coder`|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1ece81d6a8c0` · [字段定义](../../DATASET.md)*
