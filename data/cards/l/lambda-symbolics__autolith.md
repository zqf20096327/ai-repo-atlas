# lambda-symbolics/autolith

⭐ 807 · Common Lisp · ISC · 推送 2026-12-16 · [GitHub](https://github.com/lambda-symbolics/autolith) · [官网](https://autolith.org) · 组织维护

**运行于 Common Lisp 镜像的可自修改通用 AI 终端代理**

Autolith 是一个嵌入活跃 Common Lisp 镜像中的代理：提示输入即带语法糖的 REPL，Lisp 求值、工具调用与命令无区别。它支持对自身代码与运行状态的实时自修改（带检查点与恢复机制）、持久记忆与符号推理、基于 RLM 的大规模数据处理、经 World of Channels 的多代理协作，以及带验证标准与计划的长时程自主任务。可通过工具、技能、MCP 服务器扩展，提供多平台二进制、Nix 包与源码构建，公司另提供付费部署与支持服务。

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

- 实时自修改自身代码与运行状态，带检查点恢复
- 持久记忆、符号推理与 RLM 大规模数据处理
- World of Channels 多代理协作与长时程自主任务
- 通过工具、技能、MCP 服务器扩展能力

## 适用场景

- 在终端 REPL 中与代理交互执行长时程任务
- 让多个持久代理经频道协作处理任务
- 通过 MCP 服务器与自定义工具扩展代理能力

## 场景标签

`AI 助手` `Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: Autolith (or AL), is an agent plopped into a live [[https://en.wikipedia.org/wiki/Common_Lisp][Common Lisp]] image:
> L22: - *Multi-agent coordination:* Coordinate self-organizing councils and hierarchies
> L24: - *Long-horizon autonomy:* Pursue goals autonomously, with explicit verification

## 星数曲线

```mermaid
xychart-beta
    title "lambda-symbolics/autolith 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 538 --> 828
    line [562, 564, 566, 578, 589, 597, 599, 604, 619, 641, 657, 671, 717, 726, 734, 738, 743, 759, 766, 773, 785, 789, 797, 800, 804]
```

2026-11-17 562 → 2026-12-16 804（+242）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `1dab81887048` · [字段定义](../../DATASET.md)*
