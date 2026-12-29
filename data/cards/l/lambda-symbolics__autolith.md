# lambda-symbolics/autolith

⭐ 1,038 · Common Lisp · ISC · 推送 2026-12-27 · [GitHub](https://github.com/lambda-symbolics/autolith) · [官网](https://autolith.org) · 组织维护

**运行在 Common Lisp 镜像中的自修改通用 AI agent**

Autolith 是一个嵌入活动 Common Lisp 镜像的终端 agent：支持对自身代码与运行状态的实时检查与修改（带失败恢复机制）、持久记忆与符号推理以减少不必要的 LLM 调用、用递归语言模型（RLM）处理大规模数据以避免上下文溢出、经 World of Channels 协调多 agent 层级、按显式验证标准长程自主执行目标。能力经工具、技能、MCP 服务器与编辑器集成扩展，输入即带语法糖的 REPL。提供 Linux/macOS/BSD/Windows 二进制、Nix 包与源码构建。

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

- 运行中对自身代码与状态的自修改及失败恢复机制
- 持久记忆 + 符号推理 + RLM 大规模数据处理
- World of Channels 多 agent 协调（多模型、多推理力度）
- 工具/技能/MCP 服务器扩展，输入即 REPL

## 适用场景

- 在终端里让 agent 长程自主执行带验证标准的任务
- 处理超出上下文窗口的大规模数据/代码分析
- 以 MCP 与技能扩展定制个人 agent 工作流
- 搭建持久化多 agent 协作通道

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: Autolith (or AL), is an agent plopped into a live [[https://en.wikipedia.org/wiki/Common_Lisp][Common Lisp]] image:
> L16: - *Live self-modification:* Inspect, modify, and extend its own code and running state,
> L20: - *Large-scale data processing:* Use [[https://arxiv.org/abs/2512.24601][Recursive Language Models (RLM)]] to proce
> L68: Standalone binary releases are available for Linux, MacOS, the BSDs and Windows.

## 星数曲线

```mermaid
xychart-beta
    title "lambda-symbolics/autolith 星数(近 26 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 685 --> 1070
    line [717, 726, 734, 738, 743, 759, 766, 773, 785, 789, 797, 800, 804, 807, 938, 961, 966, 971, 980, 982, 995, 1011, 1019, 1028, 1038, 1038]
```

2026-11-30 717 → 2026-12-29 1,038（+321）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `caf3a72c280a` · [字段定义](../../DATASET.md)*
