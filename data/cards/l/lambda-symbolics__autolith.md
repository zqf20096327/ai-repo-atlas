# lambda-symbolics/autolith

⭐ 738 · Common Lisp · ISC · 推送 2026-12-03 · [GitHub](https://github.com/lambda-symbolics/autolith) · [官网](https://autolith.org) · 组织维护

**运行于 Common Lisp 镜像的可自修改通用 AI agent 终端程序**

Autolith 是一个嵌入活跃 Common Lisp 镜像中的 agent，架构介于 Emacs 与 Lisp Machine 之间：提示输入即 REPL，Lisp 求值、工具调用与命令无区别。关键机制包括带检查点与恢复的自修改、持久记忆与符号推理以减少 LLM 调用、通过递归语言模型（RLM）处理大规模数据、经由 World of Channels 的多 agent 协调，以及通过工具、skills、MCP 服务器扩展能力。面向需要长程自治任务的用户；支持 Linux/macOS/BSD/Windows 平台，说明用户无需懂 Lisp。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检查点与恢复机制支撑的实时代码自修改
- 持久记忆与符号推理减少不必要的 LLM 调用
- 多 agent 通道协调（World of Channels）
- 通过工具、skills、MCP 服务器扩展能力

## 适用场景

- 需要长时间自治推进并持久保留计划与状态的任务
- 在 REPL 中让 agent 检查并修改自身代码与运行状态
- 处理超出上下文窗口的大规模信息
- 用不同模型与角色组成多 agent 协作

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: Autolith (or AL), is an agent plopped into a live [[https://en.wikipedia.org/wiki/Common_Lisp][Common Lisp]] image:
> L15: - *Live self-modification:* Inspect, modify, and extend its own code and running state,
> L110: autolith

## 星数曲线

```mermaid
xychart-beta
    title "lambda-symbolics/autolith 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 477 --> 761
    line [521, 520, 500, 540, 551, 552, 558, 559, 560, 562, 564, 566, 578, 589, 597, 599, 604, 619, 641, 657, 671, 717, 726, 734, 738]
```

2026-11-01 521 → 2026-12-04 738（+217）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `efc54be28d27` · [字段定义](../../DATASET.md)*
