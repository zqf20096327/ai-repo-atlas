# microsoft/fabric-architecture-review

⭐ 34 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/microsoft/fabric-architecture-review) · 组织维护

**对 Microsoft Fabric 租户做元数据级架构与治理审查的加速器**

FAR 通过仅读取元数据的扫描（不查询业务数据行）对 Microsoft Fabric 租户进行端到端审查，70 条规则覆盖架构、治理、运营、可靠性、安全五个维度，输出发现项、解释与后续行动，并以顾问报告、Power BI 治理模型、对话式 Data Agent、资产知识图谱及独立应用形式交付。可在 Fabric 内以流水线部署，也可在工作站本地运行三阶段流程；支持 FUAM/FCA 可选连接丰富证据，并提供面向工作区所有者的受限报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 70 条规则覆盖架构/治理/运营/可靠性/安全五个维度，仅元数据扫描不读取业务行
- 结果以顾问报告、Power BI 模型、Data Agent、知识图谱和独立应用多种形式交付
- 支持 Fabric 流水线部署与本地三阶段运行两种方式
- 可选 FUAM/FCA 连接补充活动、容量与共享证据

## 适用场景

- 对 Fabric 租户做端到端的治理与安全评估
- 审查工作区边界、命名、敏感度标签等治理配置
- 在容量与成本维度识别需调查的区域
- 向工作区所有者分发仅限其授权范围的报告

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: FAR reviews workspace design, configuration and access, then explains each finding
> L63: - **Agents, app and ontology:** explore results conversationally or visually.
> L10: Explore results in Power BI, the FAR app, a Data Agent or local Markdown/PDF reports.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/fabric-architecture-review 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 27 --> 35
    line [28, 29, 31, 34, 34]
```

2026-11-12 28 → 2026-12-11 34（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `ecd15ef4765a` · [字段定义](../../DATASET.md)*
