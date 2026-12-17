# lambda-symbolics/autolith

⭐ 938 · Common Lisp · ISC · 推送 2026-12-17 · [GitHub](https://github.com/lambda-symbolics/autolith) · [官网](https://autolith.org) · 组织维护

**运行在 Common Lisp 镜像中的可自我修改通用 AI agent 终端程序**

Autolith 是嵌入活体 Common Lisp 镜像的通用 agent：可检视、修改并扩展自身代码与运行状态，失败修改有恢复机制；通过持久记忆、符号推理与压缩减少不必要的 LLM 调用；借助递归语言模型（RLM）处理大规模数据而不撑爆上下文；经"频道世界"协调多 agent 委员会与层级，支持带验证标准与计划的长程自主任务；可通过工具、技能、MCP 服务器扩展。提供 Linux/macOS/BSD/Windows 二进制、Nix 包与源码构建；公司另提供付费部署与支持服务。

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

- 活体自我修改：检视/修改自身代码与运行状态，带恢复机制
- 符号推理与持久记忆，减少不必要的 LLM 调用
- RLM（递归语言模型）处理大规模数据，避免撑爆上下文
- 多 agent 协调的 World of Channels，不同模型与推理力度混用

## 适用场景

- 长程自主任务：按明确验证标准持续推进目标
- 让 agent 自我修改扩展以适应用户偏好与任务需求
- 用多 agent 频道分工处理大规模信息处理工作

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: Autolith (or AL), is an agent plopped into a live [[https://en.wikipedia.org/wiki/Common_Lisp][Common Lisp]] image:
> L20: - *Large-scale data processing:* Use [[https://arxiv.org/abs/2512.24601][Recursive Language Models (RLM)]] to proce

## 星数曲线

```mermaid
xychart-beta
    title "lambda-symbolics/autolith 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 540 --> 831
    line [564, 566, 578, 589, 597, 599, 604, 619, 641, 657, 671, 717, 726, 734, 738, 743, 759, 766, 773, 785, 789, 797, 800, 804, 807]
```

2026-11-18 564 → 2026-12-17 807（+243）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `37215555a86c` · [字段定义](../../DATASET.md)*
