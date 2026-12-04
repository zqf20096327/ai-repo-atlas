# simota/agent-skills

⭐ 106 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/simota/agent-skills) · [官网](https://simota.github.io/agent-skills/) · 个人维护

**为 Claude Code/Codex CLI 等 agent 终端提供 90 个专项技能**

以 SKILL.md 形式组织的 agent 技能库：90 个全局技能覆盖开发、安全、测试、设计、合规、FinOps、可观测性等领域，另有 3 个仓库本地扩展。通过 make link 将技能目录软链到 Claude Code、Codex CLI、Antigravity CLI 的技能目录，支持单一 git pull 更新所有 CLI。内置 Nexus 编排器设计并执行 agent 链，附 49 个 Recipe 与 11 个 Skill Pack。技能与模型无关，实际可用性需在运行时验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 90 个全局技能 + 3 个项目本地扩展（orbit/lore/darwin）
- make link 将同一工作树软链到三个 CLI 技能目录
- Nexus 编排器设计并运行 agent 链
- 遵循 Anthropic Agent Skills 规范的 SKILL.md 组织

## 适用场景

- 为 Claude Code/Codex CLI 补充专项领域技能
- 用 Nexus 编排多 agent 协作完成任务
- 团队共享一套可跨 CLI 同步更新的技能库

## 场景标签

`多智能体` `编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: - 90 Global Agents + 3 Project-local Extensions: the repository's own operating skills (`orbit`, `lore`, `darwin`) s
> L11: - Platform Agnostic: works with Claude Code, Codex CLI, Antigravity CLI, and others
> L69: - **90 global skills** are the active, reusable roster under `<skill-name>/SKILL.md`.

## 星数曲线

```mermaid
xychart-beta
    title "simota/agent-skills 星数(近 14 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04"]
    y-axis "stars" 94 --> 107
    line [96, 97, 95, 99, 98, 99, 100, 101, 102, 103, 104, 105, 106, 106]
```

2026-11-01 96 → 2026-12-04 106（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 low · 依据 README sha `621f0cd7b853` · [字段定义](../../DATASET.md)*
