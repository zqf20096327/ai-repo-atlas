# sixb-ai/sixb

⭐ 142 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/sixb-ai/sixb) · [官网](https://docs.sixb.ai) · 组织维护

**给开发者的本体驱动 TypeScript 框架，构建人和 AI agent 共用的业务软件**

TypeScript 框架，按 Connect/Prepare/Model/Build 四层组织项目目录：连接 Pipedrive、PandaDoc、QuickBooks 等业务系统，将原始表清洗为版本化数据集，再用 projection 映射到 TypeScript 定义的本体类型。内置应用含 Agent、Console、Settings 页面；内置 agent 读取同一模型、经 Sixb CLI 在沙箱中请求数据与动作，权限沿用提问者或由 workflow 配置，运行在用户配置的语言模型上。全部本地运行，无需数据库与 API key。0.1.x 版本可能包含破坏性变更。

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

- TypeScript 单一定义业务本体，数据变更时对象跟随更新
- 内置 agent 基于同一本体模型查询数据并经 CLI 沙箱请求动作
- 动作带类型检查与调用者权限校验，可回写到源系统
- 本地运行，无需配置数据库和 API key

## 适用场景

- 将 CRM、财务等业务系统数据接入统一模型并构建管理应用
- 让 AI agent 基于企业业务数据问答并执行带权限的动作
- 围绕客户、设备、工单等实体搭建服务型企业的数字化运营系统

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A TypeScript framework for ontology-powered apps and AI.
> L86: The built-in agent works from the same model. It reads your types,
> L89: workflow, you decide its access. It runs on the language models

## 星数曲线

```mermaid
xychart-beta
    title "sixb-ai/sixb 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-21"]
    y-axis "stars" 137 --> 143
    line [138, 139, 140, 141, 142, 141, 142, 142]
```

2026-11-22 138 → 2026-12-21 142（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fab0d879217d` · [字段定义](../../DATASET.md)*
