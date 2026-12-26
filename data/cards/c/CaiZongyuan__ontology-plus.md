# CaiZongyuan/ontology-plus

⭐ 3 · TypeScript · 推送 2026-11-25 · [GitHub](https://github.com/CaiZongyuan/ontology-plus) · 个人维护 · 中文 README

**用自然语言建模业务系统的本体驱动开发工作台**

ontology-plus 是一个本体驱动的软件建模与应用组装工作台：用户用自然语言描述业务系统，通过 AI 助手在四个项目步骤（需求、原型、业务模型、交付）中逐步细化，产出 11 模型本体套件、交互式原型、不可变开发包、MCP 服务器与 Ontology Skills。所有变更经由 ontology-core 的类型化 AST 与两级校验器，Agent 运行与手动编辑记录于线性历史，支持撤销与恢复。需 Node.js 20+ 与 pnpm 9，从源码安装，可部署至 Cloudflare Workers。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 模型本体套件（M1–M7、ME、MU、MM、MI）作为单一事实来源
- 两级校验：Consistency Error 阻塞确认，Stage Warning 允许渐进建模
- Agent Run 全程留痕：Change Summary、一键撤销、追加式恢复
- 编译产出 Development Packages、Ontology MCP Servers 与 SKILL.md 技能

## 适用场景

- 用对话方式从一句话需求推进到可交付的开发包
- 为现有系统做本体抽取并编译 MCP 服务器
- 需要可审计、可撤销的 AI 辅助建模流程

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: Describe the business system you want to build in plain language, refine it with one **AI Assistant** across four **
> L86: Users talk to one **AI Assistant** throughout the workbench. Behind it, seven specialist `AgentSessionKind`s handle
> L88: - **Project Steps & Technical Details**: `REQUIREMENT` (Requirements), `PROTOTYPE_CO_DESIGN` (Prototype, bound 1-to

## 星数曲线

```mermaid
xychart-beta
    title "CaiZongyuan/ontology-plus 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `e7d393bd6392` · [字段定义](../../DATASET.md)*
