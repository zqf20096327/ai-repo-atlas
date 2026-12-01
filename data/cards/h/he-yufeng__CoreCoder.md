# he-yufeng/CoreCoder

⭐ 1,982 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**给学习者的千行级极简编码 agent 参考实现，可读可改可 fork**

一个约 1,688 行引擎/3,768 行总量的极简 AI 编码 agent，用纯 Python 实现，定位为可通读、可打断点修改的参考实现。核心是围绕大模型的工具调用循环，提供 8 个工具（读写文件、shell、grep、子 agent 等）、三级上下文压缩、plan mode、hooks 与 checkpoints，改盘/执行操作前需用户确认。默认走 OpenAI 兼容 API，可经 LiteLLM 可选后端接入更多提供方；支持 REPL 与一次性模式。面向想理解编码 agent 原理并自行 fork 的开发者，README 附 8 篇双语解读文章。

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

- 引擎约 1,688 行，全部代码可在一下午通读
- 8 个内置工具，支持 MCP 服务器扩展为 mcp__* 工具
- 三级上下文压缩（50%/70%/90% 阈值分级收缩）
- 默认 OpenAI 兼容 API，两个环境变量切换提供方

## 适用场景

- 想从源码理解编码 agent 的实际工作原理
- 在其基础上 fork 出自己的编码 agent
- 用本地 Ollama 模型在终端跑最小 agent 循环

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L29: The nanoGPT column is there as a reference point: minimal, readable, but it teaches you to train a GPT. CoreCoder i
> L37: And it really runs: reads and writes files, executes shell, spawns sub-agents, compacts context in three tiers, and
> L60: Give it a model and a key and it goes. It speaks the OpenAI-compatible API by default, and switching providers is u

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 23 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 1856 --> 1993
    line [1879, 1881, 1882, 1885, 1867, 1897, 1904, 1908, 1914, 1918, 1919, 1920, 1924, 1928, 1931, 1937, 1944, 1955, 1973, 1978, 1981, 1982, 1982]
```

2026-10-29 1,879 → 2026-12-01 1,982（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9ab13d6b5c19` · [字段定义](../../DATASET.md)*
