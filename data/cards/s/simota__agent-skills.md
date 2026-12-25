# simota/agent-skills

⭐ 113 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/simota/agent-skills) · [官网](https://simota.github.io/agent-skills/) · 组织维护

**90 个专家型 AI agent 技能包，供 Claude Code 等 CLI 使用**

按 Anthropic Agent Skills 规范组织的 agent 技能集合，包含 90 个全局技能与 3 个仓库本地扩展，覆盖开发、安全、设计、测试、FinOps、合规、可观测性等领域。通过 Nexus 编排器按任务设计并执行 agent 链，附 49 个 Recipe 与 11 个 Skill Pack。安装方式为 git clone 后用 make link 将技能目录符号链接到各 CLI 的技能目录，已存在的同名技能保留不覆盖。实际可用性依赖运行时验证，技能保持模型无关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 90 个全局技能 + 3 个仓库本地扩展（orbit/lore/darwin）
- Nexus 编排器设计并执行最小可行 agent 链
- make link 符号链接到 Claude Code/Codex CLI/Antigravity CLI 技能目录，单一 git pull 同步更新
- 按 Anthropic Agent Skills 规范组织，兼容多 CLI 运行时

## 适用场景

- 为 Claude Code / Codex CLI 配置一套多领域专家 agent 技能
- 用 Nexus 编排器为复杂任务自动组建 agent 链
- 多 CLI 共享同一份技能工作树并统一更新

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: - Nexus Orchestrator: designs the agent chain for a task and runs it
> L11: - Platform Agnostic: works with Claude Code, Codex CLI, Antigravity CLI, and others
> L69: - **90 global skills** are the active, reusable roster under `<skill-name>/SKILL.md`.

## 星数曲线

```mermaid
xychart-beta
    title "simota/agent-skills 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-22", "2026-12-25"]
    y-axis "stars" 102 --> 114
    line [103, 104, 105, 106, 107, 108, 109, 111, 112, 113]
```

2026-11-26 103 → 2026-12-25 113（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `1dccf736b598` · [字段定义](../../DATASET.md)*
