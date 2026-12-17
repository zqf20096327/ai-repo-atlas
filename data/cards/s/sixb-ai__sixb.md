# sixb-ai/sixb

⭐ 142 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/sixb-ai/sixb) · [官网](https://docs.sixb.ai) · 组织维护

**面向开发者的本体驱动 TypeScript 框架，支撑人与 AI agent 共用一套数据模型**

TypeScript 框架，按 Connect/Prepare/Model/Build 四层组织项目：通过连接器接入 Pipedrive、QuickBooks、Excel 等业务系统，将同步的数据集投影到 TypeScript 定义的本体类型，再在其上构建应用、agent 与工作流，动作可回写源系统并校验调用者权限。内置 agent 读取同一模型，经 CLI 在沙箱中查询与请求操作，运行于用户配置的语言模型。本地运行无需数据库与 API key。项目处于 0.1.x 活跃开发期，升级可能含破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Connect/Prepare/Model/Build 四层结构，按文件夹约定发现
- TypeScript 定义本体类型，源系统变更时对象跟随更新
- 内置 agent 与应用共享同一模型，经 CLI 在沙箱中操作
- 本地运行，无需设置数据库与 API key

## 适用场景

- 将 CRM、ERP 等业务系统数据整合为统一领域模型
- 在业务数据模型上构建内部运营应用
- 让 AI agent 基于同一业务模型查询数据并执行操作

## 场景标签

`Agent 框架` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L5: A TypeScript framework for ontology-powered apps and AI.
> L86: The built-in agent works from the same model. It reads your types,

## 星数曲线

```mermaid
xychart-beta
    title "sixb-ai/sixb 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 137 --> 143
    line [138, 139, 140, 141, 142, 141, 142, 142]
```

2026-11-18 138 → 2026-12-17 142（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `204bc2a6e1f1` · [字段定义](../../DATASET.md)*
