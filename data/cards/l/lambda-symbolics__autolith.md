# lambda-symbolics/autolith

⭐ 785 · Common Lisp · ISC · 推送 2026-12-09 · [GitHub](https://github.com/lambda-symbolics/autolith) · [官网](https://autolith.org) · 组织维护

**运行在 Common Lisp 镜像中的可自我修改通用 AI agent**

Autolith 是嵌入活体 Common Lisp 镜像的终端 agent：支持实时自我修改自身代码与运行状态（带检查点与恢复机制）、持久记忆与符号推理以减少 LLM 调用、基于递归语言模型（RLM）处理大规模数据、通过 World of Channels 协调多 agent 层级，并支持长时自主任务。可通过工具、skills 与 MCP 服务器扩展。交互入口是带语法糖的 REPL，无需掌握 Lisp。提供 Linux/macOS/BSD/Windows 安装包与 Nix 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自我修改自身代码与运行状态，带检查点与失败恢复机制
- RLM（递归语言模型）处理大规模数据而不撑爆上下文窗口
- World of Channels 多 agent 协调，支持不同模型/推理强度/角色
- REPL 即交互入口，Lisp 求值、工具调用与命令无差别

## 适用场景

- 在终端中以对话与 Lisp 求值混合的方式驱动编码与通用任务
- 需要长时自主运行、带验证标准的持续性任务
- 通过 MCP 服务器与 skills 扩展 agent 能力
- 多 agent 分工协作处理大规模信息

## 场景标签

`编码 Agent` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: Autolith (or AL), is an agent plopped into a live [[https://en.wikipedia.org/wiki/Common_Lisp][Common Lisp]] image:
> L21: - *Multi-agent coordination:* Coordinate self-organizing councils and hierarchies
> L25: - *Extensibility:* Extend its capabilities through tools, skills, [[https://modelcontextprotocol.io/][MCP]] servers

## 星数曲线

```mermaid
xychart-beta
    title "lambda-symbolics/autolith 星数(近 26 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 528 --> 808
    line [551, 552, 558, 559, 560, 562, 564, 566, 578, 589, 597, 599, 604, 619, 641, 657, 671, 717, 726, 734, 738, 743, 759, 766, 773, 785]
```

2026-11-11 551 → 2026-12-10 785（+234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `28d81a4a719b` · [字段定义](../../DATASET.md)*
