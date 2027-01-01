# Pick-Your-AI/pick-your-ai-research

⭐ 15 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Pick-Your-AI/pick-your-ai-research) · [官网](https://github.com/orgs/Pick-Your-AI/projects/1) · 组织维护

**为 Pick Your AI 系统搭建器收集数据契约与组件目录的研究仓库**

该仓库是 Pick Your AI（受 PCPartPicker 启发的 AI 系统配置器）的研究与共享数据层：冻结的 contracts/v1 提供 15 个 JSON Schema、组件注册表、兼容性规则、OpenAPI 与 SQL 参考实现，并附带校验脚本、双向契约兼容性检查与证据清单规范。面向贡献者和下游客户端（网站、Android/Apple 应用等姊妹仓库）提供统一数据契约；README 明示示例数据为合成数据，校验通过不代表厂商声明或生产可用性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结的 contracts/v1 基线：15 个 JSON Schema、组件注册表、OpenAPI 与 Postgres 参考
- 离线双向契约兼容性检查脚本与兼容性语料
- T0–T6 技术工作流（配置、模型选择、基础设施、检索、Agent、训练、部署）与市场研究工作流
- 证据清单 schema 与 fail-Open 政策相反的 fail-closed 数据质量规则（未知兼容性不视为兼容）

## 适用场景

- 作为下游客户端接入冻结数据契约以读取组件目录与兼容性规则
- 参与整理 AI 组件目录、价格表与兼容性规则的研究贡献
- 按证据清单规范记录组件选型的来源与校验和

## 场景标签

 · 领域:AI 基础设施/选型数据

## 证据(README 行号)

> L11: **Collect shared v1 data contracts, component catalogs, compatibility rules, pricing, and evidence for Pick Your AI
> L72: - **Canonical schemas:** `contracts/v1/schemas/` (15 JSON Schemas plus `component-registry.json`) and issue-to-kind
> L15: Research and shared data contracts for **Pick Your AI** (a volunteer project that is being set up as a non-profit),

## 星数曲线

```mermaid
xychart-beta
    title "Pick-Your-AI/pick-your-ai-research 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-12", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-01 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c5c190f8ab83` · [字段定义](../../DATASET.md)*
