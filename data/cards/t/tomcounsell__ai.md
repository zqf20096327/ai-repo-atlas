# tomcounsell/ai

⭐ 33 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/tomcounsell/ai) · [官网](https://valorengels.com) · 个人维护

**自主 AI 产品经理与工程师：在权限内核约束下代团队管项目、写代码**

Valor 是运行于 Yudame 团队聊天、通话与代码仓库中的 AI 产品经理与工程师代理，负责维护产品待办清单、按就绪检查排序需求、并在受控流程下构建和交付软件。其核心机制是模型之外的确定性内核：为每个任务分配效果等级（read/propose/act）与上限、计量开销、以追加式账本记录全部动作，并可即时无损停止任何任务；修正意见被固化为技能供所有任务读取。设计承诺可停、有界、可读、可纠四性质，并引用 RICE、AI Control 等文献。每个客户端需独立 Mac 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性内核持有权限：效果分级、开销计量、追加式账本、即时停止
- 修正意见写入技能库，供后续所有任务读取
- 构建流程含独立评审：评审与批评由未参与编写的会话执行，测试与评审通过方可合并
- 全部动作记录于不可篡改日志，崩溃后可断点续做

## 适用场景

- 把不完整的产品想法交给代理，端到端完成实现、测试与交付
- 团队聊天与通话中由代理应答、接活并汇报
- 需要动作可审计、可随时中断的自主代理运行环境

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L6: Valor Engels is an AI product manager and engineer at Yudame, built and directed by Tom Counsell. He works in a team
> L19: This repository is Valor himself. Each client gets its own Mac and its own install. A deterministic kernel outside 
> L110: - **Kernel.** Deterministic code that holds authority: effect classes and the broker, the ledger, stop, and steeri

## 星数曲线

```mermaid
xychart-beta
    title "tomcounsell/ai 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 30 --> 34
    line [32, 31, 32, 33, 33]
```

2026-11-23 32 → 2026-12-22 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `34348e612543` · [字段定义](../../DATASET.md)*
