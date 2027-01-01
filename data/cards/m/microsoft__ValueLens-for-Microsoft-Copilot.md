# microsoft/ValueLens-for-Microsoft-Copilot

⭐ 28 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/microsoft/ValueLens-for-Microsoft-Copilot) · 组织维护

**度量 Microsoft 365 Copilot 与 agent 商业价值的 Power BI 模板**

微软发布的 Power BI 报表模板与浏览器应用，用于度量 Microsoft 365 Copilot 与 agent 的使用时长、业务价值、ROI 与成本，并覆盖采用率、治理与用户反馈。数据来源为 Purview 审计日志导出的 PAX 处理后 CSV；提供三条数据路由：SharePoint（需 Power BI Pro/PPU）、Fabric（F2+ 容量）、Azure（独立安装器，开发中）。安装器标注为实验性，模板非官方 Copilot 报表，不经 Microsoft 支持渠道支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 Purview 审计日志计算 Copilot 使用时长、价值与成本
- 浏览器应用路径无需 Power BI 许可或 Azure 订阅，内置标注合成数据
- 支持 SharePoint / Fabric / Azure 三种数据接入路由
- 覆盖采用率、治理与用户反馈维度

## 适用场景

- 企业度量 M365 Copilot 部署后的 ROI 与采用情况
- 按部门分析 Copilot 使用与治理合规
- 在不购买 Fabric 容量的情况下用 SharePoint 路由生成定时报表

## 场景标签

 · 领域:企业分析/商业智能

## 证据(README 行号)

> L3: **Understand the hours and value Microsoft 365 Copilot and agents deliver.**
> L21: |**SharePoint**|No Fabric or Azure subscription. Power BI Pro/PPU, a SharePoint library and a Windows PC for the da

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/ValueLens-for-Microsoft-Copilot 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-15", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 29
    line [23, 24, 25, 26, 27, 28, 28]
```

2026-12-02 23 → 2027-01-01 28（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7b7d5cbe7b24` · [字段定义](../../DATASET.md)*
