# he-yufeng/CoreCoder

⭐ 1,998 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**约千行 Python 的极简 AI 编码代理，供阅读与分叉学习**

以教学为定位的极简编码代理实现：引擎（主循环、模型接口、上下文管理、工具、会话）约 2,165 行，全包 28 个文件可在一个下午读完。提供 bash、read_file、write_file、edit_file、glob、grep、todo_write、agent 八个工具，支持子代理、计划模式、hooks、检查点、三级上下文压缩、令牌成本统计与本地花费上限。默认说 OpenAI 兼容 API，换供应商通常只需两个环境变量，另提供可选 LiteLLM 后端。安装走 git clone 可编辑安装或 pip。定位是理解编码代理原理的可运行参考，而非日常生产工具。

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

- 主循环为围绕大模型加 8 个工具的 while 循环，全部代码可断点调试
- 三级上下文压缩（裁剪超长工具输出→摘要旧轮次→紧急全量压缩）
- edit_file 基于唯一片段锚点的搜索替换并返回 diff
- 支持计划模式、hooks、检查点、子代理与本地花费预算

## 适用场景

- 读源码理解编码代理（如 Claude Code 类工具）的工作原理
- 在其基础上分叉开发自己的编码代理
- 用任意 OpenAI 兼容模型跑通读文件—改代码—运行—汇报的完整循环

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The nanoGPT of coding agents. A 2.2k-line engine inside 4,897 readable lines of pure Python: understand how a codi
> L37: And it really runs: reads and writes files, executes shell, spawns sub-agents, compacts context in three tiers, and
> L60: Give it a model and a key and it goes. It speaks the OpenAI-compatible API by default, and switching providers is u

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `da0bf0ae8702` · [字段定义](../../DATASET.md)*
