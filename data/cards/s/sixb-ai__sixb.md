# sixb-ai/sixb

⭐ 145 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sixb-ai/sixb) · [官网](https://docs.sixb.ai) · 组织维护

**TypeScript 本体驱动框架：为人和 AI agent 构建业务软件**

Sixb 是一个 TypeScript 框架，围绕本体（ontology）建模业务数据：通过 connectors 接入 PandaDoc、Pipedrive、CompanyCam、Google Drive 等系统，经 sync 与 projection 将外部数据映射到 TypeScript 定义的对象类型；类型之上构建应用页面、带权限校验的 action（可写回源系统）与 workflow。内置 agent 读取同一模型，经 CLI 在沙箱中查询数据、请求操作，权限按对话或 workflow 配置，运行在用户配置的语言模型上。本地运行，无需数据库与 API key。项目处于 0.1.x 活跃开发期，升级可能含破坏性变更。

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

- 用 TypeScript 定义本体类型，projection 将外部系统数据映射到类型并跟随源变化
- 类型化 action 按调用者权限校验并可写回源系统
- 内置 agent 经 CLI 沙箱查询数据与请求操作，权限可按对话/workflow 配置
- 应用自带 Agent/Console/Settings 页面，本地运行无需数据库与 API key

## 适用场景

- 把 CRM、文档系统等业务数据统一建模后构建内部应用
- 在自有业务模型上搭建可执行操作的 AI agent
- 为同一领域模型开发应用、agent 与 workflow

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A TypeScript framework for ontology-powered apps and AI.
> L86: The built-in agent works from the same model. It reads your types,
> L89: workflow, you decide its access. It runs on the language models

## 星数曲线

```mermaid
xychart-beta
    title "sixb-ai/sixb 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 138 --> 146
    line [139, 140, 141, 142, 141, 142, 143, 145, 145]
```

2026-12-02 139 → 2026-12-31 145（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f6f7f79b6c62` · [字段定义](../../DATASET.md)*
