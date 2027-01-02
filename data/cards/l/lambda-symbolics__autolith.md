# lambda-symbolics/autolith

⭐ 1,077 · Common Lisp · ISC · 推送 2027-01-01 · [GitHub](https://github.com/lambda-symbolics/autolith) · [官网](https://autolith.org) · 组织维护

**可自我修改的 Common Lisp 终端 AI agent 运行环境**

Autolith 是驻留在活 Common Lisp 镜像中的通用 AI agent：提示输入即带语法糖的 REPL，用户无需懂 Lisp。支持运行中检查并修改自身代码（含失败恢复）、持久记忆与符号推理以减少不必要的 LLM 调用、通过递归语言模型（RLM）处理大规模数据、多 agent 通过 Channel 世界协作，以及带验证标准与计划持久化的长时自主任务。可通过工具、技能、MCP 服务器扩展，提供 Linux/macOS/BSD 二进制与 Nix 包。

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

- 活镜像内自我修改并带失败恢复机制
- 持久记忆 + 符号推理减少不必要的 LLM 参与
- 递归语言模型（RLM）处理超上下文窗口数据量
- 经 World of Channels 协调多模型多 agent

## 适用场景

- 在终端 REPL 中以对话方式执行长时自主任务
- 让 agent 处理超出上下文窗口的大规模数据
- 构建多个持久 agent 分工协作的工作流
- 通过 MCP 服务器和技能扩展 agent 能力

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: Autolith (or AL), is an agent plopped into a live [[https://en.wikipedia.org/wiki/Common_Lisp][Common Lisp]] image:
> L16: - *Live self-modification:* Inspect, modify, and extend its own code and running state,
> L37: Lisp evaluation, tool calls, and commands. Your prompt input is a [[https://en.wikipedia.org/wiki/Read%E2%80%93eval

## 星数曲线

```mermaid
xychart-beta
    title "lambda-symbolics/autolith 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 706 --> 1099
    line [738, 743, 759, 766, 773, 785, 789, 797, 800, 804, 807, 938, 961, 966, 971, 980, 982, 995, 1011, 1019, 1028, 1038, 1054, 1057, 1067, 1067]
```

2026-12-04 738 → 2027-01-02 1,067（+329）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b692700ab441` · [字段定义](../../DATASET.md)*
