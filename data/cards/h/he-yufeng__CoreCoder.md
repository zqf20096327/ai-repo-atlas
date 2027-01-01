# he-yufeng/CoreCoder

⭐ 2,015 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**约千行可读代码的极简编程 Agent，供学习并派生自己的实现**

以 Claude Code 为参照的极简 coding agent，用纯 Python 实现，引擎约 2,726 行（去空行与注释后），全包 31 个文件 7,498 行。核心是围绕模型的 while 循环加 8 个工具（bash/读写文件/编辑/glob/grep/todo/子 agent），支持三级上下文压缩、子 agent 编队、plan mode、hooks、MCP 扩展与令牌/费用统计；改动性调用需用户确认。附带 8 篇中英双语源码解读文章，定位为理解与 fork 的学习基础，而非生产级助手。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 引擎 2,726 行可一次读完，全程可断点修改重跑
- 8 个工具 + 可选 MCP；子 agent 支持 depends_on 顺序分支
- 三级上下文压缩（50%/70%/90% 阈值，摘要向前传递）
- 经 OpenAI 兼容接口配置任意 provider，含本地 Ollama

## 适用场景

- 阅读源码理解 coding agent 的工作机制
- 在其最小核心上 fork 出自己的 agent
- 用兼容 OpenAI 的任意 LLM 驱动终端编程助手

## 场景标签

`编码 Agent` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L3: **The nanoGPT of coding agents. A 2.7k-line engine inside 7,498 readable lines of pure Python: understand how a codi
> L33: Strip a coding agent down and the core is a `while` loop around a model, plus a few tools that let it act. The hard
> L60: corecoder                                             # interactive REPL

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1985 --> 2017
    line [1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996, 1998, 2000, 2002, 2004, 2005, 2006, 2007, 2010, 2013, 2015, 2014, 2015, 2015]
```

2026-12-03 1,989 → 2027-01-01 2,015（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `309f6e76dda4` · [字段定义](../../DATASET.md)*
