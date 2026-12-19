# MrPeppersDev/agent-infrastructure-landscape

⭐ 10 · HTML · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/MrPeppersDev/agent-infrastructure-landscape) · [官网](https://mrpeppersdev.github.io/agent-infrastructure-landscape/) · 个人维护

**为构建 agent 系统的开发者提供带引证的基础设施选型目录**

覆盖 agent 技术栈的对比型目录数据集，收录 1,006 个系统、99 个属性列，分为记忆层、研究基准、框架、检索/数据基础设施、模型与服务运维五个家族，每个单元格附来源引用与可验证性分级。提供选型问答、兼容性检查、依赖过期检测（GitHub Action/CLI）、成本估算等工具，并以 MCP server（26 个只读工具）暴露给编码 agent。数据经 bot 每日/每周巡检与 PR+CI 门禁保持更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,006 个系统 × 99 列的对比目录，每格带引用与 T1–T3 可验证性分级
- GitHub Action 检测依赖清单中 archived/deprecated/acquired/stale 的 AI 组件
- MCP server 提供 26 个只读工具（ask_catalog、check_stack、find_alternatives 等）
- 数据 CC-BY-4.0、代码 Apache 2.0，全部变更经 PR 与 CI 门禁合入

## 适用场景

- 为我的多 agent 系统逐层挑选框架、记忆层与向量库并获取引用依据
- 在 CI 中拦截团队引入已归档或停更的 AI 依赖包
- 评估 Mem0/Zep 等记忆方案在我的应用规模下的成本
- 让编码 agent 在添加 AI 包前先查目录核对状态

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Underneath is an open, comparative catalog of **1,006 systems** across the agent stack. Every cell links to the sour
> L13: ## Five catalogs in one dataset
> L59: The MCP server exposes the catalog to Claude Code, Claude Desktop, Cursor or any MCP client. It provides 26 read-on

## 星数曲线

```mermaid
xychart-beta
    title "MrPeppersDev/agent-infrastructure-landscape 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e1e0247202d2` · [字段定义](../../DATASET.md)*
