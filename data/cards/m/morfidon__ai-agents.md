# morfidon/ai-agents

⭐ 38 · 推送 2026-11-25 · [GitHub](https://github.com/morfidon/ai-agents) · 个人维护

**50+ 只读 AI 审计 agent 清单：审查代码而非修改**

一套由 50+ 个专门化 AI agent 组成的代码库审计资料库，按 10 个分析阶段组织，覆盖安全漏洞、架构坏味道、测试缺口、文档漂移、依赖供应链、合规与可观测性等方向。每个 agent 提供统一的方法论结构（目标、方法、检查项、输出格式、严重度与置信度框架），以只读方式生成结构化发现，不做代码修改。使用方式是把 agent 说明交给编码 agent 在目标仓库上运行，可单独运行或组合成完整审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 个窄领域 agent，按 10 个分析阶段组织
- 只读审查：分析代码但不做任何修改
- 统一方法论：目标/方法/检查项/输出格式/严重度与置信度
- 含聚合编排 agent 去重、按严重度与置信度排序发现

## 适用场景

- 对现有代码库做安全、架构、测试方面的系统性审计
- 让编码 agent 在闲置 token 下按需运行指定审计项
- 开发团队按结构化报告排定修复优先级

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **50+ specialized AI agents** that analyze repos and help you find:
> L11: These agents are organized into **10 analysis phases** and are designed to **review code, not modify it**.
> L129: When you have spare tokens, give your coding agent the Spare Tokens folder and point it to the project you want re
> L133: Each agent is designed to be run independently or as part of a comprehensive audit. They follow a **read-only** ap

## 星数曲线

```mermaid
xychart-beta
    title "morfidon/ai-agents 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 37 --> 40
    line [38, 39, 38, 38]
```

2026-11-23 38 → 2026-12-22 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8e794cec493b` · [字段定义](../../DATASET.md)*
