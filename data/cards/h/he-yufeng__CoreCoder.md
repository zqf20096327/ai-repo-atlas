# he-yufeng/CoreCoder

⭐ 2,000 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**给想读懂并 fork 编码 agent 的开发者：约千行 Python 的最小可运行 agent**

以极简方式实现 coding agent 核心的 Python 项目：agent 循环、模型接口、上下文管理、8 个工具（bash、文件读写编辑、glob、grep、todo、子 agent）、会话与 CLI，共 28 个文件、5,047 行可读代码。定位是学习与 fork 的活体参考而非日常生产工具，配套 8 篇双语源码解读文章。默认说 OpenAI 兼容 API，两个环境变量即可切换提供商，含 LiteLLM 可选后端、MCP 工具接入、三级上下文压缩、hooks、plan mode 与本地成本上限。磁盘改动与命令执行前需用户确认。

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

- 约 2,210 行引擎代码可在一个下午通读，含双语源码解读系列文章
- 8 个工具构成完整 agent 循环，支持 plan mode、hooks、checkpoints 与子 agent
- OpenAI 兼容 API 默认，两个环境变量切换提供商，可选 LiteLLM 后端路由百余提供商
- 三级上下文压缩与本地 token/费用统计、消费上限控制

## 适用场景

- 读懂一个 coding agent 的完整实现后再写自己的
- 在本地打断点、改代码、重跑来实验 agent 机制
- 教学中作为可运行的最小 agent 参考

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The nanoGPT of coding agents. A 2.2k-line engine inside 5,047 readable lines of pure Python: understand how a codi
> L33: I've always felt coding agents get talked about as if they were arcane. Strip a tool like Claude Code or Cursor all
> L37: And it really runs: reads and writes files, executes shell, spawns sub-agents, compacts context in three tiers, and

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 24 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1925 --> 2006
    line [1931, 1937, 1944, 1955, 1973, 1978, 1981, 1982, 1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996, 1998, 2000]
```

2026-11-21 1,931 → 2026-12-20 2,000（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `868faa4de17a` · [字段定义](../../DATASET.md)*
