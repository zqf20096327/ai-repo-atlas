# he-yufeng/CoreCoder

⭐ 2,010 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**给开发者的极简可读 AI 编码代理引擎，用于学习和 fork**

以 Claude Code 为参照的极简编码代理 Python 实现：主循环约二十行，含 8 个工具（bash、文件读写编辑、glob、grep、todo、子代理），支持流式输出、三级上下文压缩、plan mode、hooks、checkpoints、模型回退链与本地花费上限。默认走 OpenAI 兼容 API，可用 LiteLLM 后端接入更多提供商。定位为可整篇读完、可断点改写的活参考实现，README 配 8 篇双语解读文章；明确说明目的不是成为日常工具。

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

- 8 个工具构成的完整 agent 主循环，引擎 2,569 行、全包 6,966 行
- OpenAI 兼容 API 默认接入，两个环境变量即可切换 DeepSeek/Ollama 等提供商
- 可选 LiteLLM 后端路由上百个提供商，支持思维链流式展示
- 提供 plan mode、hooks、checkpoints 与本地花费上限（CORECODER_MAX_COST_USD）

## 适用场景

- 想读懂一个编码代理如何工作再 fork 自己的版本
- 在本地用自己的 API key 跑一个可审查的极简编码代理
- 教学场景中作为 agent 主循环与工具调用的可运行参考

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The nanoGPT of coding agents. A 2.6k-line engine inside 6,966 readable lines of pure Python: understand how a codi
> L33: I've always felt coding agents get talked about as if they were arcane. Strip a tool like Claude Code or Cursor all
> L37: And it really runs: reads and writes files, executes shell, spawns sub-agents, compacts context in three tiers, and

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1975 --> 2013
    line [1978, 1981, 1982, 1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996, 1998, 2000, 2002, 2004, 2005, 2006, 2007, 2010]
```

2026-11-27 1,978 → 2026-12-26 2,010（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a0a51e2acb19` · [字段定义](../../DATASET.md)*
