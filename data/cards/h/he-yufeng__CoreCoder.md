# he-yufeng/CoreCoder

⭐ 1,981 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**约千行 Python 的极简编码 agent 参考实现，供阅读与 fork**

受 Claude Code 启发的极简 AI 编码 agent，引擎约 1,667 行、全包 26 文件约 3,734 行纯 Python，定位为可运行的源码教材：用 while 循环加八个工具（bash、文件读写编辑、glob、grep、todo、子 agent）实现完整 agent 环路，支持计划模式、hooks、检查点、三级上下文压缩与 token 花费统计。默认说 OpenAI 兼容 API，换 provider 只改两个环境变量，可选 LiteLLM 后端。磁盘变更与命令执行需用户确认。作者明言其用途是理解原理后 fork，而非日常生产工具。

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

- 1,667 行引擎 + 3,734 行全包，全部代码一个下午可读完
- 八个工具构成完整 agent 环路，支持子 agent 与三级上下文压缩
- 默认 OpenAI 兼容 API，两个环境变量切换 provider，可选 LiteLLM 路由百余个
- 破坏性操作需用户确认，提供计划模式、hooks 与检查点

## 适用场景

- 想理解编码 agent 内部工作原理时通读源码
- 基于极简实现 fork 出自己的编码 agent
- 在本地用任意 OpenAI 兼容模型跑通读写文件、执行命令的完整 agent 环路

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The nanoGPT of coding agents. A 1.6k-line engine inside 3,734 readable lines of pure Python: understand how a codi
> L37: And it really runs: reads and writes files, executes shell, spawns sub-agents, compacts context in three tiers, and
> L60: Give it a model and a key and it goes. It speaks the OpenAI-compatible API by default, and switching providers is u

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 24 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 1856 --> 1992
    line [1873, 1877, 1879, 1881, 1882, 1885, 1867, 1897, 1904, 1908, 1914, 1918, 1919, 1920, 1924, 1928, 1931, 1937, 1944, 1955, 1973, 1978, 1981, 1981]
```

2026-10-27 1,873 → 2026-11-29 1,981（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2fc63fd71ea4` · [字段定义](../../DATASET.md)*
