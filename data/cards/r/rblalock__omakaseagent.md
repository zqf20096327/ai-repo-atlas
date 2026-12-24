# rblalock/omakaseagent

⭐ 22 · JavaScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/rblalock/omakaseagent) · [官网](https://omakaseagent.com) · 个人维护

**给 AI 编码 agent 用的质量标准技能包：12 条规则+评审门+项目记忆**

以 npm 包分发的可移植 agent 质量标准：包含十二条规则、评审量规与项目记忆文件（taste.md、decisions.md），通过 `npx omakaseagent init` 安装到仓库。提供 omakase-engineer、omakase-critic、omakase-archivist 三个 lead agent 与路由技能，适配 Claude Code、Cursor、OpenCode、Grok、Codex 等 harness；init 可重复运行且不覆盖既有记忆文件，源码为 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十二规则、评审量规与 .omakaseagent 项目记忆三件套
- 三个原生 lead agent（engineer/critic/archivist），specialist 内部委派
- 一条命令适配多种 harness（Claude Code/Cursor/OpenCode/Grok/Codex）
- init 可重复运行且不覆盖已有 taste.md 与 decisions.md

## 适用场景

- 让 Claude Code / Cursor 中的 agent 按统一标准产出代码
- 在仓库中沉淀 agent 的品味与决策记忆
- 对 agent 的重要输出执行评审门（critique）

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: Omakase is a **portable quality standard** for agent work: twelve rules, a critique rubric, and project memory (`.o
> L21: Paste this into your agent (Claude Code, Cursor, wherever it lives). The setup is agentic, not a script:

## 星数曲线

```mermaid
xychart-beta
    title "rblalock/omakaseagent 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 20 --> 23
    line [21, 22, 21, 22, 22]
```

2026-11-25 21 → 2026-12-24 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ea53c88b8c70` · [字段定义](../../DATASET.md)*
