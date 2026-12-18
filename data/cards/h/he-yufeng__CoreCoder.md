# he-yufeng/CoreCoder

⭐ 1,996 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**千行级可读 Python 编码 agent 教学参考实现，供学习与 fork**

以约 2,122 行引擎、共 4,734 行 Python 实现的极简编码 agent：主循环加 8 个工具（bash、文件读写、glob、grep、todo、子 agent），支持 plan mode、hooks、三级上下文压缩、模型回退链与本地花费上限。默认走 OpenAI 兼容 API，可选 LiteLLM 后端接入百余 provider。README 定位为理解与 fork 的活参考，配套 8 篇双语源码解读文章，明确不以替代生产工具为目标。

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

- 引擎约 2,122 行、全库 4,734 行可一次读完
- 8 个工具实现完整 agent 循环，含子 agent 生成
- 三级上下文压缩（机械裁剪→摘要→最紧形式）
- 回退链、花费预算上限与 MCP 服务器接入

## 适用场景

- 通过通读源码理解编码 agent 的实际工作机制
- 在可运行的最小实现上改动、做自己的 fork
- 用少量代码跑通读写文件、执行命令、报告结果的完整 agent 流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L33: I've always felt coding agents get talked about as if they were arcane. Strip a tool like Claude Code or Cursor all
> L37: And it really runs: reads and writes files, executes shell, spawns sub-agents, compacts context in three tiers, and

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1922 --> 2003
    line [1928, 1931, 1937, 1944, 1955, 1973, 1978, 1981, 1982, 1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996]
```

2026-11-19 1,928 → 2026-12-18 1,996（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bdf948f46503` · [字段定义](../../DATASET.md)*
