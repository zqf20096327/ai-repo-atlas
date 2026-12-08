# anthropics/knowledge-work-plugins

⭐ 37,717 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/anthropics/knowledge-work-plugins) · 组织维护

**面向知识工作者的 11 个 Claude 插件集合**

Anthropic 开源的知识工作插件仓库，为 Claude Cowork 与 Claude Code 提供 11 个按职能打包的插件（productivity、sales、customer-support、product-management、marketing、legal、finance、data、enterprise-search、bio-research、cowork-plugin-management）。每个插件捆绑 skills、connectors（经 MCP 接入 Slack/Notion/Snowflake 等外部工具）、slash commands 与 sub-agents；全部组件为 markdown 与 JSON 文件，无代码与构建步骤。仅托管 Anthropic 自有插件，PR 不活跃维护，可从 claude.com/plugins 安装或经 Claude Code 的 marketplace 命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 0,32 位贡献者
- 涨星:近 1 天 **+135**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:— · 协议:MCP

## 能力要点

- 11 个按职能分类的插件：覆盖生产力、销售、客服、产品、营销、法务、财务、数据等
- 每个插件捆绑 skills、MCP connectors、slash commands 与 sub-agents
- 全部组件基于 markdown 与 JSON 文件，无代码、无基础设施、无构建步骤
- 提供 cowork-plugin-management 插件用于创建/定制自有插件

## 适用场景

- 按职能为团队配置 Claude 的工作流与领域知识
- 将公司术语、流程与工具栈定制进插件
- 在 Claude Code 中经 marketplace 命令安装插件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: Plugins that turn Claude into a specialist for your role, team, and company. Built for Claude Cowork, also compatibl
> L12: Each plugin bundles the skills, connectors, slash commands, and sub-agents for a specific job function. Out of the 
> L66: - **Connectors** wire Claude to the external tools your role depends on — CRMs, project trackers, data warehouses, 

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/knowledge-work-plugins 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 34957 --> 37927
    line [35204, 35348, 35463, 35568, 35658, 35784, 36140, 36303, 36424, 36524, 36570, 36619, 36645, 36693, 36736, 36941, 37083, 37191, 37261, 37335, 37433, 37517, 37571, 37608, 37637, 37680, 37680]
```

2026-11-08 35,204 → 2026-12-08 37,680（+2,476）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `31f848f3f4de` · [字段定义](../../DATASET.md)*
