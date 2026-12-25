# he-yufeng/CoreCoder

⭐ 2,007 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**极简可读的 AI 编码 agent，供学习与 fork 的教学参考实现**

以约 2,488 行引擎、6,655 行纯 Python 实现的极简编码 agent，定位为可通读、可断点改写的参考实现：agent 主循环、模型接口、上下文、工具与会话均可在一个下午读完。提供 bash/文件读写/grep 等 8 个内置工具，支持 plan mode、hooks、checkpoints、三级上下文压缩、token 花费统计与本地花费上限。默认走 OpenAI 兼容 API，可用 LiteLLM 可选后端接入更多供应商。README 附 8 篇中英双语源码解读文章；作者明确说明目的不是成为日常主力工具，而是供学习后 fork。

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

- 约 2.4k 行引擎、全库可端到端通读的编码 agent 参考
- 8 个内置工具 + MCP 服务器扩展为 mcp__* 工具
- 默认 OpenAI 兼容 API，两个环境变量切换供应商；可选 LiteLLM 后端
- plan mode、hooks、checkpoints、三级上下文压缩与花费预算控制

## 适用场景

- 通读源码理解编码 agent 的核心工作原理
- 在此基础上 fork 出自己的 coding agent
- 用不同 LLM 供应商（DeepSeek/Ollama 等）跑通 agent 循环

## 场景标签

`编码 Agent` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L3: **The nanoGPT of coding agents. A 2.4k-line engine inside 6,655 readable lines of pure Python: understand how a codi
> L27: |What it's for|understand one, then fork your own|production coding assistant|terminal pair-programming|minimal GPT
> L103: Eight tools: `bash`, `read_file`, `write_file`, `edit_file`, `glob`, `grep`, `todo_write` (a task checklist the ag

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1970 --> 2010
    line [1973, 1978, 1981, 1982, 1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996, 1998, 2000, 2002, 2004, 2005, 2006, 2007]
```

2026-11-26 1,973 → 2026-12-25 2,007（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b7158020c0be` · [字段定义](../../DATASET.md)*
