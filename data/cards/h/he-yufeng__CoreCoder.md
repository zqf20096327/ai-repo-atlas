# he-yufeng/CoreCoder

⭐ 1,996 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**千行级 Python 编码 agent 参考实现：读懂原理后 fork 自用**

受 Claude Code 启发的极简编码 agent，引擎约 1,968 行、全包 27 文件 4,379 行纯 Python，定位为可通读、可断点调试的活参考而非日用工具。核心是包着大模型的 while 循环加八个工具（bash、文件读写、glob、grep、todo、子 agent），支持 plan 模式、hooks、检查点、三级上下文压缩、令牌成本统计与本地花费上限。默认走 OpenAI 兼容 API，可选 LiteLLM 后端接入更多提供方。安装方式为 pip 或 git clone 后可编辑安装。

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

- 约 1,968 行引擎 + 4,379 行全包纯 Python，可一个下午通读
- 八个工具构成完整 agent 循环，写盘与执行命令前需用户确认
- OpenAI 兼容 API 默认接入，环境变量切换提供方，可选 LiteLLM 后端
- 三级上下文压缩、模型回退链、本地花费预算控制

## 适用场景

- 通读源码理解编码 agent 的工作机制
- fork 一份改造出自己的编码 agent
- 用 DeepSeek/OpenAI/Ollama 等模型在终端完成修 bug、加功能的小任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L33: I've always felt coding agents get talked about as if they were arcane. Strip a tool like Claude Code or Cursor all
> L37: And it really runs: reads and writes files, executes shell, spawns sub-agents, compacts context in three tiers, and
> L60: Give it a model and a key and it goes. It speaks the OpenAI-compatible API by default, and switching providers is u

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1917 --> 2004
    line [1924, 1928, 1931, 1937, 1944, 1955, 1973, 1978, 1981, 1982, 1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997]
```

2026-11-18 1,924 → 2026-12-17 1,997（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8b0b8d754afa` · [字段定义](../../DATASET.md)*
