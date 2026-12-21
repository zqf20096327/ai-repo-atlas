# he-yufeng/CoreCoder

⭐ 2,002 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**千行级可读 Python 编码代理，供学习、运行与 fork**

以极简 Python（引擎约 2,313 行、全包约 5,598 行）实现的编码代理，定位为可通读、可打断点修改的参考实现：主循环、8 个工具（bash/读写文件/编辑/glob/grep/todo/子代理）、三级上下文压缩、计划模式、hooks、检查点与本地费用预算控制。默认走 OpenAI 兼容 API，可选 LiteLLM 后端。提供 PyPI 安装与源码克隆两种途径，附 8 篇中英双语源码解读文章；官方说明其目的不是日用工具，而是理解与二次开发的基础。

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

- 8 个工具与主循环构成的最小 agent 引擎，全文可在一下午读完
- 默认 OpenAI 兼容 API，两个环境变量切换 DeepSeek/Ollama 等提供方
- 三级上下文压缩（50%/70%/90% 阈值）与本地美元花费上限控制
- 可选 MCP 服务器接入（~/.corecoder/mcp.json）扩展为 mcp__* 工具

## 适用场景

- 通读源码理解编码 agent 的工作机制
- 作为基础 fork 出自己的编码代理
- 用自有 API key 在终端运行最小 agent 循环处理代码任务

## 场景标签

`编码 Agent` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L33: I've always felt coding agents get talked about as if they were arcane. Strip a tool like Claude Code or Cursor all
> L37: And it really runs: reads and writes files, executes shell, spawns sub-agents, compacts context in three tiers, and
> L60: Give it a model and a key and it goes. It speaks the OpenAI-compatible API by default, and switching providers is u

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1931 --> 2008
    line [1937, 1944, 1955, 1973, 1978, 1981, 1982, 1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996, 1998, 2000, 2002]
```

2026-11-22 1,937 → 2026-12-21 2,002（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bbb8e7278778` · [字段定义](../../DATASET.md)*
