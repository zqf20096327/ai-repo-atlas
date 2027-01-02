# vivkersatin/ai-team-os

⭐ 8 · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vivkersatin/ai-team-os) · 个人维护 · 中文 README

**给多 AI agent 团队的治理方法集：决策标准、派工与记忆治理**

以 Markdown 文档与 14 个 agent skill 形式分发的方法论仓库：包含设计原则、项目目标、实证研究三份标准文档，以及免费模型强制派工、额度换手链、两层记忆治理与 GC、专家会议流程、红灯（付款/删除/对外发送）人工确认等运行机制。安装方式为将 skill 文件夹复制进 agent 的 skill 目录并改写三件套为自己的项目标准。MIT 许可，架构声明已冻结。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个 agent skill，覆盖决策、派工、交付核验与记忆治理
- 免费额度低于 20% 自动换备援模型的换手链机制
- 红灯操作（付款、删除、对外发送）必须人工确认，免费模型只接触公开信息
- 三层架构：用户拍板、主力 agent 分派验收、免费模型群执行

## 适用场景

- 让多个不同额度的 AI 模型分工协作开发项目
- 为个人 agent 建立决策取舍与验收标准文档
- 定期组织多模型专家会议审查各系统并落地改进

## 场景标签

`Agent 记忆` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: AI Team OS is an operating system distilled from real daily use: decision standards, dispatch workflow, delivery dis
> L24:   └─ 主力 agent（總經理：拆題、派工、驗收、整合、紅燈把關）
> L32: You (the boss, decisions only) → lead agent (general manager: split, dispatch, verify, integrate, red-line gate) → 

## 星数曲线

```mermaid
xychart-beta
    title "vivkersatin/ai-team-os 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2027-01-01 8 → 2027-01-02 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3ca07f20a7f7` · [字段定义](../../DATASET.md)*
