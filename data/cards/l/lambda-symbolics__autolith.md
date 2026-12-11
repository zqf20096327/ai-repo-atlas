# lambda-symbolics/autolith

⭐ 785 · Common Lisp · ISC · 推送 2026-12-09 · [GitHub](https://github.com/lambda-symbolics/autolith) · [官网](https://autolith.org) · 组织维护

**可自我修改的 Common Lisp 终端 AI agent**

Autolith 是运行于活态 Common Lisp 镜像中的通用 agent：可检查、修改并扩展自身代码与运行状态，带检查点与恢复机制以应对失败的修改；通过持久记忆、符号推理与压缩减少不必要的 LLM 调用；用递归语言模型（RLM）处理大规模数据而不撑爆上下文；经 World of Channels 协调多 agent 层级，支持不同模型与推理力度；可长时程自主执行目标。提供二进制、Nix 与源码构建，支持六类平台，交互界面为带语法糖的 REPL，README 声明无需懂 Lisp。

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

- 活态自我修改自身代码与运行状态，带检查点与恢复机制
- 持久记忆、符号推理与压缩以减少 LLM 调用
- RLM 方式处理大规模数据，避免上下文溢出
- World of Channels 多 agent 协调，可配不同模型与推理力度

## 适用场景

- 在终端以对话方式执行长时程的自主任务
- 让 agent 自我修改与扩展自身能力以适配任务
- 通过 MCP 服务器、工具与技能扩展集成到编辑器等软件
- 处理超出上下文窗口的大规模信息

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L14: Autolith (or AL), is an agent plopped into a live [[https://en.wikipedia.org/wiki/Common_Lisp][Common Lisp]] image:
> L16: - *Live self-modification:* Inspect, modify, and extend its own code and running state,
> L26: - *Extensibility:* Extend its capabilities through tools, skills, [[https://modelcontextprotocol.io/][MCP]] servers

## 星数曲线

```mermaid
xychart-beta
    title "lambda-symbolics/autolith 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 529 --> 808
    line [552, 558, 559, 560, 562, 564, 566, 578, 589, 597, 599, 604, 619, 641, 657, 671, 717, 726, 734, 738, 743, 759, 766, 773, 785, 785]
```

2026-11-12 552 → 2026-12-11 785（+233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d7b8498d2498` · [字段定义](../../DATASET.md)*
