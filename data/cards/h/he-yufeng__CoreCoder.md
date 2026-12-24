# he-yufeng/CoreCoder

⭐ 2,006 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**约千行 Python 的极简 AI 编码 agent，供学习与 fork**

受 Claude Code 启发的极简编码 agent，引擎约 2,487 行、全包 6,339 行纯 Python，定位是可通读、可断点修改的参考实现而非日常生产力工具。核心是一个 while 主循环加 8 个工具（bash/读写文件/grep/sub-agent 等），支持 plan mode、hooks、checkpoints、三级上下文压缩、token/费用统计与本地预算上限。默认走 OpenAI 兼容 API，可用 LiteLLM 可选后端接入更多 provider。推荐 git clone 可编辑安装以便边读边改。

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

- 引擎约 2,487 行，整个项目可在一个下午通读
- 8 个核心工具：bash、文件读写编辑、glob、grep、todo、sub-agent
- 支持 MCP：~/.corecoder/mcp.json 中的服务器作为额外工具接入
- 费用统计与 CORECODER_MAX_COST_USD 本地支出上限

## 适用场景

- 通读源码理解编码 agent 的内部机制
- fork 出自己的编码 agent 变体
- 用 DeepSeek/Kimi 等模型在本地跑通 agent 循环做实验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The nanoGPT of coding agents. A 2.4k-line engine inside 6,339 readable lines of pure Python: understand how a codi
> L60: Give it a model and a key and it goes. It speaks the OpenAI-compatible API by default, and switching providers is u
> L97: Eight tools: `bash`, `read_file`, `write_file`, `edit_file`, `glob`, `grep`, `todo_write` (a task checklist the age

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1950 --> 2011
    line [1955, 1973, 1978, 1981, 1982, 1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996, 1998, 2000, 2002, 2004, 2005, 2006]
```

2026-11-25 1,955 → 2026-12-24 2,006（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `46a5f517532b` · [字段定义](../../DATASET.md)*
