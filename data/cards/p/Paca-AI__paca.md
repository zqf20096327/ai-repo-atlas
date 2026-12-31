# Paca-AI/paca

⭐ 2,252 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Paca-AI/paca) · [官网](https://paca-ai.org)

**让 AI Agent 与人类协作的自治擎开源项目管理平台**

Paca 是一个自托管的开源项目管理平台（Apache 2.0，Go 编写），支持 Scrum/Kanban 看板、冲刺管理、BDD 规格、文档协作与甘特图。其定位是让 AI Agent 与人类在同一看板上作为队友协作：Agent 被分配到冲刺、领取任务、撰写 Gherkin 场景，并可通过 Git 集成在 pull request 上回复、提交与修 CI。工作流、数据模型与 UI 均可通过配置文件和 WASM 插件定制，内置插件市场。需要自行托管部署，无付费版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Agent 作为看板上的正式队员参与冲刺与任务领取
- WASM 插件系统（Go/Rust/AssemblyScript）+ 插件市场，能力沙箱与权限模型
- Git 集成：Agent 在 pull request 上回复、提交、审查并修复 CI
- IAM 式角色授权、SSO/MFA 等企业权限机制

## 适用场景

- 让 AI Agent 参与团队的冲刺规划与任务执行
- 自托管替代 Jira/Trello 的项目管理看板
- 通过插件扩展定制工作流与数据模型
- 在代码仓库中直接与 Agent 协作处理 PR 与 issue

## 场景标签

 · 领域:项目管理/团队协作工具

## 证据(README 行号)

> L45: Paca is a **non-profit, community-driven** project: a **self-hosted project management platform** where AI agents a
> L47: Jira gives you a backlog. ClickUp gives you automations. Monday gives you dashboards. **Paca gives your AI agents a
> L49: Everything about Paca — its workflow, its data model, its UI — is **configurable and extendable via plugins**.

## 星数曲线

```mermaid
xychart-beta
    title "Paca-AI/paca 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2106 --> 2265
    line [2119, 2122, 2123, 2135, 2145, 2150, 2160, 2170, 2179, 2183, 2185, 2189, 2195, 2202, 2205, 2208, 2214, 2216, 2221, 2225, 2230, 2232, 2236, 2237, 2249, 2252]
```

2026-12-02 2,119 → 2026-12-31 2,252（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `793e1fff939d` · [字段定义](../../DATASET.md)*
