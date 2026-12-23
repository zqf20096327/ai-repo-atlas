# he-yufeng/CoreCoder

⭐ 2,005 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**给学习者的极简 AI 编码 agent：~2400 行引擎可读可改可 fork**

以教学为目的的最小编码 agent 实现：引擎约 2,451 行（含 CLI/打包共 6,113 行纯 Python），通过 while 循环加 8 个工具（bash/读写文件/编辑/glob/grep/todo/sub-agent）实现读取文件、改代码、运行验证的完整循环。默认走 OpenAI 兼容 API，两个环境变量即可切换 provider；提供计划模式、hooks、三级上下文压缩、模型回退链与本地花费上限。定位为可运行的参考实现供阅读与 fork，README 不主张作为日常生产工具。提供 PyPI 包与可编辑安装两种方式，离线测试套件覆盖 Linux/macOS/Windows。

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

- 约 2,451 行引擎 + 8 个工具构成完整 agent 循环，全程可断点调试
- OpenAI 兼容 API 默认接入，环境变量切换 provider，可选 LiteLLM 后端路由百余 provider
- 三级上下文压缩（修剪工具输出→摘要→紧急收缩）与 ordered fallback 模型回退链
- 本地花费上限（CORECODER_MAX_COST_USD）与 token/成本逐次报告

## 适用场景

- 想读懂编码 agent 内部机制的开发者
- 以最小实现为起点 fork 出自己的编码 agent
- 本地用 Ollama 或 DeepSeek 等 API 跑通一个极简编码 agent 做实验

## 场景标签

`编码 Agent` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L27: |What it's for|understand one, then fork your own|production coding assistant|terminal pair-programming|minimal GPT
> L95: Eight tools: `bash`, `read_file`, `write_file`, `edit_file`, `glob`, `grep`, `todo_write` (a task checklist the age

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1938 --> 2011
    line [1944, 1955, 1973, 1978, 1981, 1982, 1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996, 1998, 2000, 2002, 2004, 2005]
```

2026-11-24 1,944 → 2026-12-23 2,005（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d6bebe0e1a0e` · [字段定义](../../DATASET.md)*
