# manusco/resonance

⭐ 39 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/manusco/resonance) · 组织维护

**面向编码 Agent 的跨工具技能库与斜杠命令系统**

Resonance 是一套可放入任意项目的 AI agent 技能库，将通用编码 agent 转化为遵循统一协议的专家流程集合。包含 73 个跨 12 个领域（战略、工程、设计、营销、销售、运营等）的技能与 38 个斜杠命令（/plan、/build、/ship 等），单源通过 Forge 编译为 Claude Code、Cursor、Codex、opencode、Antigravity 的原生格式，并提供 .resonance/ 项目记忆在会话间持久化架构与决策。克隆后即可使用，无需额外安装步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 73 个技能，每个为含前置条件、步骤算法、Recovery 路径与完成定义的结构化协议
- 38 个斜杠命令覆盖规划、构建、验证、交付全流程
- 单源编译到 Claude Code/Cursor/Codex/opencode/Antigravity 原生格式
- .resonance/ 项目记忆随会话加载并由 agent 回写

## 适用场景

- 用统一的斜杠命令驱动编码 agent 完成规划、TDD 构建与发布
- 让 agent 在多个工具间共享同一套操作标准与项目记忆
- 为团队沉淀战略、营销、销售等非编码领域的 agent 流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Resonance is an AI agent skill library you drop into any project. It turns a general coding agent into a roster of 
> L23: - **Cross-tool by design.** One source compiles to the native format of every major agent tool. The `SKILL.md` / `A

## 星数曲线

```mermaid
xychart-beta
    title "manusco/resonance 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-23", "2026-12-25"]
    y-axis "stars" 38 --> 41
    line [39, 40, 39, 39]
```

2026-11-26 39 → 2026-12-25 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `565ae6ce47bb` · [字段定义](../../DATASET.md)*
