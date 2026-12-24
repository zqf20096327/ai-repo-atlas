# openaccountant/skills

⭐ 165 · MIT · 推送 2026-04-09 · [GitHub](https://github.com/openaccountant/skills) · 组织维护

**44 个面向 AI agent 的开源财务技能集合（SKILL.md 格式）**

以 SKILL.md 格式发布的财务技能库，共 44 个技能，覆盖个人理财（债务偿还、净资产、预算）、企业与自由职业者（损益表、现金流预测、发票账龄）及税务（Schedule C 归类、季度税、折旧）三类场景。兼容 Claude Code、Cursor、Codex、Gemini CLI、Copilot 等十余种 agent，通过 npx skills add 安装到各平台配置目录。技能双模式运行：配合 Wilson CLI 直接查询数据库，或基于 CSV/表格的手动流程。另提及付费版 Open Accountant Pro。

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

- 44 个财务技能，按个人/企业/共享三类组织
- 兼容十余种支持 SKILL.md 的 agent 平台并列出各平台发现路径
- 双模式：Wilson CLI 直连数据查询或 CSV 手动流程
- npx skills add 支持整库或单个技能安装

## 适用场景

- 为 Claude Code / Cursor 等 agent 添加记账与报税能力
- 让 agent 生成损益表、现金流预测等财务报表
- 个人用户做债务偿还计划与订阅审计

## 场景标签

 · 领域:财务/会计工具

## 证据(README 行号)

> L3: Free, open-source financial skills for AI agents. Works with Wilson CLI, Claude Code, Cursor, OpenAI Codex, Gemini C
> L59: |Skill|Description|
> L118: Every skill works in two modes:

## 星数曲线

```mermaid
xychart-beta
    title "openaccountant/skills 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 128 --> 168
    line [131, 137, 141, 142, 143, 145, 146, 147, 149, 152, 154, 155, 156, 157, 158, 160, 161, 162, 164, 165, 165]
```

2026-11-25 131 → 2026-12-24 165（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-23 · 置信度 high · 依据 README sha `4154a16df86e` · [字段定义](../../DATASET.md)*
