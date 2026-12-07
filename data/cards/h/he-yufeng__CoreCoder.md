# he-yufeng/CoreCoder

⭐ 1,989 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**千行级可读 Python 编码 agent，供学习与 fork**

以 Claude Code 类生产编码 agent 为蓝本的极简重实现：引擎（主循环、模型接口、上下文、工具、会话）约 1,758 行，全包 26 文件 3,892 行，定位是可通读、可断点改写的参考实现而非日用工具。功能包含 8 个工具（bash/文件读写编辑/glob/grep/todo/子 agent）、plan 模式、hooks、checkpoints、三级上下文压缩与 token 花费统计；默认走 OpenAI 兼容 API，可配 LiteLLM 可选后端。所有改盘与执行命令操作需用户确认。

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

- 引擎约 1,758 行纯 Python，端到端可通读、可断点修改重跑
- 8 个工具 + MCP 服务器接入（mcp__* 工具）
- 三级上下文压缩（机械裁剪→摘要→紧急压缩）
- 模型回退链与 temperature 400 重试等供应商兼容处理

## 适用场景

- 通读源码理解编码 agent 的实际工作机制
- 在此基础上 fork 出自己的 agent
- 本地跑通读写文件、执行命令的最小 agent 循环

## 场景标签

`编码 Agent` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L3: **The nanoGPT of coding agents. A 1.7k-line engine inside 3,892 readable lines of pure Python: understand how a codi
> L37: And it really runs: reads and writes files, executes shell, spawns sub-agents, compacts context in three tiers, and
> L60: Give it a model and a key and it goes. It speaks the OpenAI-compatible API by default, and switching providers is u

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1855 --> 2001
    line [1867, 1897, 1904, 1908, 1914, 1918, 1919, 1920, 1924, 1928, 1931, 1937, 1944, 1955, 1973, 1978, 1981, 1982, 1985, 1989, 1988, 1987, 1988, 1989]
```

2026-11-07 1,867 → 2026-12-07 1,989（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `05b355665dce` · [字段定义](../../DATASET.md)*
