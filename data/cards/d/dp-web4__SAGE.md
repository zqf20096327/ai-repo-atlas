# dp-web4/SAGE

⭐ 30 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/dp-web4/SAGE) · 个人维护

**给持久化本地 AI 实体提供身份、记忆与治理回路的认知内核**

SAGE 是一个研究阶段的实验环境：将冻结的本地 LLM 置于持久化的身份、记忆、工具、感官与治理层中，观察该系统跨会话能否注意到、发起、修正并延续行为。公开仓库包含内核架构与研究记录（意识循环、SNARC 显著性机制、IRP 插件框架、联邦 fleet 架构），主动的能力实验在私有仓库继续。目前是需开发者自行搭建的研究栈，非一键应用，README 明确区分已测量、部分实现与仅规划的内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 身份、记忆、证据处理与受治理动作作为一等持久化状态围绕模型存续
- 公开 fleet 清单记录 8 台机器、21 个实例、5 个模型家族与 2700+ 育成会话
- settle 持久结论、相似问题提示与可选 skill 捕获等已合并机制（#574/#584/#585）
- README 区分已测量、薄弱实现与仅愿景的工作

## 适用场景

- 研究持久化身份与记忆对 agent 跨会话行为的影响
- 在治理约束下观察本地模型的自主活动记录
- 检阅可核查的实验工件与研究历史

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: SAGE is a working research environment for persistent AI beings: local models situated in a durable identity, memory
> L17: SAGE is the cognition/embodiment research layer in the broader Web4 stack:
> L48: This is currently a developer-operated research stack, **not** a one-command desktop app. The fleet's working envir

## 星数曲线

```mermaid
xychart-beta
    title "dp-web4/SAGE 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-15", "2027-01-02"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-04 29 → 2027-01-02 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `033e25b7c0d2` · [字段定义](../../DATASET.md)*
