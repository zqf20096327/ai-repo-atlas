# he-yufeng/CoreCoder

⭐ 2,004 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**给想理解并 fork 编码 agent 的开发者的极简可读实现**

以极简 Python 实现的 AI 编码 agent：引擎（主循环、模型接口、上下文、工具、会话）约 2,365 行，全包 29 个文件、5,706 行，可在一个下午通读。提供八种工具（bash、文件读写编辑、glob、grep、todo、子 agent）、三级上下文压缩、计划模式、hooks、检查点、模型回退链与本地花费上限。默认走 OpenAI 兼容 API，可通过环境变量切换 provider，可选 LiteLLM 后端。定位是可运行的教学参考，供阅读和 fork，而非日常生产力工具；带 8 篇中英双语解读文章。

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

- 引擎约 2,365 行纯 Python，通读无隐藏魔法
- 八种工具 + 子 agent + 三级上下文压缩
- 默认 OpenAI 兼容 API，环境变量切换 provider，可选 LiteLLM 后端
- 8 篇中英双语源码解读文章

## 适用场景

- 想读懂编码 agent 内部机制后再自己实现
- 在断点处修改代码并重跑，以此为基础 fork
- 作为极简参考理解流式解析、重试与上下文管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L33: I've always felt coding agents get talked about as if they were arcane. Strip a tool like Claude Code or Cursor all
> L37: And it really runs: reads and writes files, executes shell, spawns sub-agents, compacts context in three tiers, and

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 24 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1938 --> 2010
    line [1944, 1955, 1973, 1978, 1981, 1982, 1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996, 1998, 2000, 2002, 2004]
```

2026-11-23 1,944 → 2026-12-22 2,004（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `11d7da2c21ea` · [字段定义](../../DATASET.md)*
