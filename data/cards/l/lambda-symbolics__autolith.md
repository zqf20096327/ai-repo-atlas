# lambda-symbolics/autolith

⭐ 797 · Common Lisp · ISC · 推送 2026-12-11 · [GitHub](https://github.com/lambda-symbolics/autolith) · [官网](https://autolith.org) · 组织维护

**可自我修改的 Common Lisp 通用 AI agent 终端程序**

Autolith 是运行在实时 Common Lisp 镜像中的 agent，支持检查、修改和扩展自身代码与运行状态，并带检查点与恢复机制；通过持久记忆、符号推理与压缩减少不必要的 LLM 调用，使用递归语言模型（RLM）处理大规模数据，经由 World of Channels 协调多 agent 层级。输入提示即带语法糖的 REPL，支持 MCP 服务器与工具/技能扩展。提供 Linux/macOS/BSD/Windows 安装包与 Nix 包，多平台可用；上手不要求会 Lisp。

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

- 实时自我修改：可检查并修改自身代码与运行状态，带检查点恢复机制
- 符号推理与持久记忆，减少不必要的 LLM 调用
- World of Channels 多 agent 协调，支持不同模型与推理档位
- 支持 MCP 服务器与 RLM 大规模数据处理

## 适用场景

- 长期自主任务：设定目标并按验证标准持续推进
- 搭建多 agent 协作的组织结构（councils/hierarchies）
- 通过 MCP 与工具扩展构建个人化的 Lisp 运行环境

## 场景标签

`多智能体` `Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: Autolith (or AL), is an agent plopped into a live [[https://en.wikipedia.org/wiki/Common_Lisp][Common Lisp]] image:
> L16: - *Live self-modification:* Inspect, modify, and extend its own code and running state,
> L26: - *Extensibility:* Extend its capabilities through tools, skills, [[https://modelcontextprotocol.io/][MCP]] servers

## 星数曲线

```mermaid
xychart-beta
    title "lambda-symbolics/autolith 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 535 --> 812
    line [558, 559, 560, 562, 564, 566, 578, 589, 597, 599, 604, 619, 641, 657, 671, 717, 726, 734, 738, 743, 759, 766, 773, 785, 789]
```

2026-11-13 558 → 2026-12-12 789（+231）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `3466258419d9` · [字段定义](../../DATASET.md)*
