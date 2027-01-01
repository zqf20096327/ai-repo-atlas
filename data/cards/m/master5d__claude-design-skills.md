# master5d/claude-design-skills

⭐ 47 · MIT · 推送 2026-12-31 · [GitHub](https://github.com/master5d/claude-design-skills) · 个人维护

**为 Claude Code 装载 UI/UX 设计专长的技能插件包**

一个纯 Markdown 的 Claude Code 插件，按三层组织：6 个可调用的设计技能（动画、UI 清理、可访问性、SEO 元数据、动效性能、产品界面设计，收录自 Emil Kowalski 等三位作者的仓库快照）、两个以 agent 为内核的设计画布（Pencil/Paper，经 MCP 暴露读写工具）、以及外部灵感训练工具列表。无 hooks、脚本或 MCP 服务端，需 Claude Code 2.1.275+ 通过 plugin marketplace 安装；不同来源技能建议存在冲突，文档列出了取舍规则。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个设计技能：emil-design-eng、baseline-ui、fixing-accessibility、fixing-metadata、fixing-motion-performance、interface-design
- 支持 Pencil/Paper 画布通过 MCP 让 Claude 直接操作设计文件并导出代码
- 纯 Markdown 实现，无 hooks、脚本和 MCP server
- 文档列出各来源技能间的建议冲突及推荐取舍

## 适用场景

- 让 Claude Code 在写前端时按动画与 UI 打磨方法论生成动效
- 对已有界面做可访问性（ARIA/WCAG）与 SEO 元数据审查
- 在 Pencil/Paper 画布上让 agent 协作设计并导出代码

## 场景标签

`编码 Agent` `代码审查` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L20: The plugin is Markdown only. It has no hooks, no scripts and no MCP servers.
> L24: Skills are instruction files that load design expertise into your agent. This plugin bundles 6 of them.

## 星数曲线

```mermaid
xychart-beta
    title "master5d/claude-design-skills 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-20", "2026-12-21", "2026-12-30", "2027-01-01"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 47, 47]
```

2026-12-03 44 → 2027-01-01 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `03e4a4d700e5` · [字段定义](../../DATASET.md)*
