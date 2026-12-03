# he-yufeng/CoreCoder

⭐ 1,989 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**千行 Python 极简编程 Agent，供学习源码后自行分叉**

以可通读为目标的极简 coding agent：引擎约 1,738 行、全包 26 文件 3,872 行纯 Python，提供主循环、8 个工具（bash/文件读写/grep/子 Agent 等）、三级上下文压缩、plan mode、hooks、checkpoints 与 token 成本统计。默认走 OpenAI 兼容 API，经两个环境变量切换模型服务商，可选 LiteLLM 后端。定位不是日常生产工具，而是可打断点、可修改重跑的源码读物，配套 8 篇中英双语解析文章。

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

- 8 个工具与 while 循环主循环，端到端可运行
- 三级上下文压缩：机械裁剪→摘要→紧急收缩
- 支持 OpenAI 兼容 API、模型回退链与思维链流式显示
- 提供 8 篇中英双语源码解析文章

## 适用场景

- 通读源码理解 coding agent 的实际工作机制
- 在其基础上分叉开发自己的编程 Agent
- 用最小实现对比学习生产级 agent 的架构设计

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The nanoGPT of coding agents. A 1.7k-line engine inside 3,872 readable lines of pure Python: understand how a codi
> L37: And it really runs: reads and writes files, executes shell, spawns sub-agents, compacts context in three tiers, and
> L60: Give it a model and a key and it goes. It speaks the OpenAI-compatible API by default, and switching providers is u

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 23 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 1855 --> 2001
    line [1881, 1882, 1885, 1867, 1897, 1904, 1908, 1914, 1918, 1919, 1920, 1924, 1928, 1931, 1937, 1944, 1955, 1973, 1978, 1981, 1982, 1985, 1989]
```

2026-10-31 1,881 → 2026-12-03 1,989（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `64a684e39873` · [字段定义](../../DATASET.md)*
