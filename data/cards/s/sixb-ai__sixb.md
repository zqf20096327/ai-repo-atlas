# sixb-ai/sixb

⭐ 145 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sixb-ai/sixb) · [官网](https://docs.sixb.ai) · 组织维护

**给开发者的 TypeScript 本体框架：统一数据模型驱动应用与 agent**

基于 Bun 的 TypeScript 框架，按约定目录组织四层：connectors（接入 PandaDoc、Pipedrive 等系统）、datasets（版本化数据表）、ontology（用 TypeScript 定义业务对象类型与关联）、app/agent/workflow（查询与操作同一模型）。actions 带类型检查与调用者权限校验，可回写源系统；内置 agent 读取类型、查询实时数据、经 CLI 在沙箱内请求执行动作。本地运行无需数据库与 API key，自带 Agent/Console/Settings 页面，MIT 许可。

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

- 四层约定目录：connectors/syncs、datasets、ontology、app/agent/workflow
- TypeScript 定义本体对象类型，projection 将数据集行映射到类型并随源变更
- 内置 agent 经 Sixb CLI 在沙箱中查询数据、请求动作，权限随上下文配置
- 本地运行无需数据库与 API key，自带 Agent/Console/Settings 页面

## 适用场景

- 把 CRM、文档系统等业务数据整合到统一本体模型上
- 在同一数据模型上同时构建业务应用与 agent 工作流
- 为业务系统构建带权限校验、可回写源系统的自动化动作

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A TypeScript framework for ontology-powered apps and AI.
> L86: The built-in agent works from the same model. It reads your types,
> L89: workflow, you decide its access. It runs on the language models

## 星数曲线

```mermaid
xychart-beta
    title "sixb-ai/sixb 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 139 --> 146
    line [140, 141, 142, 141, 142, 143, 145, 145]
```

2026-12-04 140 → 2027-01-02 145（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `113cc6069d9f` · [字段定义](../../DATASET.md)*
