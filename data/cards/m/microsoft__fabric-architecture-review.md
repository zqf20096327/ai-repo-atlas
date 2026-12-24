# microsoft/fabric-architecture-review

⭐ 36 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/microsoft/fabric-architecture-review) · 组织维护

**对 Microsoft Fabric 租户做元数据级架构与安全评审的加速器**

面向 Microsoft Fabric 管理员的方案加速器：仅扫描元数据（不读取业务数据行），按 75 条规则评估架构、治理、运营、可靠性与安全五个维度并给出评分与下一步动作。结果可通过 Power BI 治理模型、FAR 应用、对话式 Data Agent、知识图谱与本地 Markdown/PDF 报告浏览；支持可选 FUAM/FCA 连接补充活动与容量证据，以及限定可见范围的工作区负责人报告。README 声明其非官方支持产品，存在失败风险。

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

- 75 条规则覆盖架构、治理、运营、可靠性、安全五个维度
- 仅元数据扫描，不查询客户业务数据行
- 结果以 Power BI 模型、应用、Data Agent、知识图谱与本地报告呈现
- 可选 FUAM/FCA 连接补充活动、容量与共享证据

## 适用场景

- 对 Fabric 租户做端到端架构与安全评审
- 评审后生成行动计划并对比整改前后的结果
- 为工作区管理员提供限定范围的安全查看视图
- 评估计划中的工作区迁移或 SKU 变更影响

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L11: Assess the architecture, governance and security of your Microsoft Fabric estate.
> L15: Explore results in Power BI, the FAR app, a Data Agent or local Markdown/PDF reports.
> L72: - **Agents, app and ontology:** explore results conversationally or visually.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/fabric-architecture-review 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-24"]
    y-axis "stars" 28 --> 37
    line [29, 31, 34, 35, 36, 36]
```

2026-11-25 29 → 2026-12-24 36（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `50adb7800636` · [字段定义](../../DATASET.md)*
