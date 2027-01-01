# MrBekoX/root-agent-skill-framework

⭐ 57 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MrBekoX/root-agent-skill-framework) · 个人维护

**运行在 Grok Bot 上的 Root Agent 多 Bot 协调框架（提示与技能模板）**

非代码项目，而是提示与技能工程仓库：提供 Root Agent 的角色描述、20 个 Root 技能与 2 个可选 Lead 技能模板，文本被复制到 Grok Bot 或通过分享链接添加。Root Agent 作为用户单一入口，澄清需求后按 0–3 分级模型决定团队结构：tier 0 由其自做，tier 1 直管单个 Specialist，tier 2/3 将日常管理移交 Lead，并保留独立评审门与回读校验。支持每日自动更新自身技能文本，用户可关闭或撤销；需注意 live Grok Bot 行为未经完整验证。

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

- 按任务范围自动选择 0–3 分级的团队结构，Lead 接管 tier 2/3 日常管理
- 20 个具名技能覆盖澄清、规划、名册、派发等阶段（route-and-dispatch / lead-handoff 等）
- 交接包与回读门：delivery key 防重复执行，独立评审与审批过期机制
- 每日自动检查仓库并更新自身技能，支持撤销与保留用户自定义规则

## 适用场景

- 在 Grok Bot 上让一个 Root 入口自动组建并管理多 Bot 团队完成复合任务
- 需要跨多个领域分工并带独立评审环节的请求处理
- 希望 Bot 团队的技能描述随上游仓库自动更新

## 场景标签

`Agent 框架` `多智能体` `提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: This repository is the source for the description, skills and templates of **Root Agent**, a coordinator Bot that ru
> L55: Root Agent is the user's single entry point. The user writes what they want and never has to create a Bot or design
> L79: Root Agent chooses the structure based on **the whole accepted scope**, not how the request is worded. Apply distin

## 星数曲线

```mermaid
xychart-beta
    title "MrBekoX/root-agent-skill-framework 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-16", "2026-12-21", "2027-01-01"]
    y-axis "stars" 53 --> 58
    line [54, 55, 56, 57, 57]
```

2026-12-03 54 → 2027-01-01 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4c8fa99235ca` · [字段定义](../../DATASET.md)*
