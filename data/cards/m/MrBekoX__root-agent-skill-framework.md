# MrBekoX/root-agent-skill-framework

⭐ 57 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/MrBekoX/root-agent-skill-framework) · 个人维护

**在 Grok Bot 上运行的 Root Agent 编排技能框架**

一个提示词与技能工程项目（非代码项目）：提供 Root Agent 的描述、19 个 Root 技能与 2 个可选 Lead 技能模板，文本被复制进 Grok Bot 或附加到 Bot。Root Agent 作为用户单一入口，澄清请求、按难度分级（tier 0-3）组建 Bot 团队、将 tier 2/3 领域委托给 Lead 管理、持有独立评审门并回传带证据的结果。运行平台为 Grok Bot（v0.68.1 桌面版无 `/` 技能菜单的兼容性已说明）；当前版本 0.3.12 的线上行为未经验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个 Root 技能覆盖接单、规划、组建、派发、质量、恢复、报告、清理等阶段
- 按 tier 0-3 模型确定团队结构，无固定人数，超限时拆分为多个 Lead 团队
- Lead 交接包带交付密钥与回读门，旧版本或转述不能释放新工作
- 每个技能统一六段结构，含审批边界与密钥卫生规则

## 适用场景

- 在 Grok Bot 中用一个入口把请求拆解为多 Bot 协作任务
- 需要独立评审门与交接审计的多领域工作流
- 按任务复杂度自动匹配单专家或 Lead 管理团队

## 场景标签

`多智能体` `提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: This repository is the source for the description, skills and templates of **Root Agent**, a coordinator Bot that ru
> L33: Root Agent is the user's single entry point. The user writes what they want and never has to create a Bot or design
> L57: Root Agent chooses the structure based on **the whole accepted scope**, not how the request is worded. Apply distin

## 星数曲线

```mermaid
xychart-beta
    title "MrBekoX/root-agent-skill-framework 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-04", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 52 --> 58
    line [53, 54, 55, 56, 57, 57]
```

2026-11-23 53 → 2026-12-22 57（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3bb920869ef1` · [字段定义](../../DATASET.md)*
