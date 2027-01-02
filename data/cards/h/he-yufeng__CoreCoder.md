# he-yufeng/CoreCoder

⭐ 2,016 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**千行级可读编码 agent，供学习后自建**

以 Python 编写的极简编码 agent：核心是一个包裹模型调用的 while 循环加 8 个工具（bash/读写文件/glob/grep/todo/子 agent），支持流式输出、三级上下文压缩、变更前确认、子 agent 编排、token 与费用统计、MCP 扩展与工作区技能。作者定位为源码阅读教材而非生产工具，配套 8 篇中英双语解读文章，鼓励读者通读后 fork 出自己的版本。通过 pip 安装，跨 Linux/macOS/Windows 运行。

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

- 引擎 2,772 行、全包 7,597 行，单日可通读
- 8 个工具 + 可选 MCP 配置扩展工具集
- 三级递进的上下文压缩（50%/70%/90% 阈值）
- 子 agent 支持 1-8 个 worker、最多 4 并发、depends_on 顺序分支

## 适用场景

- 通读源码理解编码 agent 的工作机制
- 在最小内核上 fork 出自己的 agent 变体
- 作为库用几行代码接入任意 LLM 执行编码任务
- 在终端用自然语言让 agent 修改、审查代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The nanoGPT of coding agents. A 2.8k-line engine inside 7,597 readable lines of pure Python: understand how a codi
> L33: Strip a coding agent down and the core is a `while` loop around a model, plus a few tools that let it act. The hard
> L35: The engine (loop, model interface, context, tools, sessions) is 2,772 lines once you drop blank lines and comments.

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1985 --> 2017
    line [1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1995, 1996, 1997, 1996, 1998, 2000, 2002, 2004, 2005, 2006, 2007, 2010, 2013, 2015, 2014, 2015, 2015]
```

2026-12-04 1,988 → 2027-01-02 2,015（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6c2bbf5907f4` · [字段定义](../../DATASET.md)*
