# treeleaves30760/agy-codex-claude-develop-skills

⭐ 3 · Shell · MIT · 推送 2026-11-27 · [GitHub](https://github.com/treeleaves30760/agy-codex-claude-develop-skills) · [官网](https://pairmux.treeleaves30760.com) · 个人维护 · 中文 README

**三模型接力开发的 Agent Skill：Gemini 构思、GPT 规划、Claude 实现**

一个 SKILL.md 格式的多智能体软件开发技能：通过 pairmux 打开三个真实终端，让 Antigravity CLI（Gemini）构思方案、GPT-6.2-Astra 编写实现计划并复查 diff、Claude Code（Opus 5.5）编码与跑测试，编排者只负责中转消息，三代理互不通信。人在环节中挑选想法、批准计划，可随时接管任一终端；每阶段产物落盘为文件（01-ideas.md 至 04-review.md），修复轮数有上限。使用各家官方 CLI 与用户自己的登录，禁止读取 token 或直接调用 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段流水线：Gemini 构思 → GPT 规划/审查 → Claude 实现与测试，每阶段工具与模型固定
- 基于 pairmux 驱动官方交互式 CLI，凭据屏幕交还给人（wait --human）
- 文件即交接物：每步产出编号 md 文件，运行可追溯、可复现
- 支持 Claude Code、Codex、Antigravity 或 KohakuTerrarium creature 作为编排者

## 适用场景

- 给仓库加一个功能时让三个不同厂商的模型互相检查工作
- 想在多个终端中观察并随时接管各编码代理的执行过程
- 把已熟悉的 Claude Code / Codex / Antigravity TUI 纳入 KohakuTerrarium 编排流程

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L12: An open-source Agent Skill (`SKILL.md`) for **multi-agent software development**.
> L13: Three coding agents hand one feature down the line, each in its own real terminal opened by
> L16: 1. **Antigravity CLI (Gemini 4 Neon/Carbon)** brainstorms the approaches.
> L18: 3. **Claude Code on Opus 5.5** implements the plan and runs the tests.
> L21: over at any moment. The orchestrator can be Claude Code, Codex CLI, Antigravity, or a

## 星数曲线

```mermaid
xychart-beta
    title "treeleaves30760/agy-codex-claude-develop-skills 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `f261a1e9c863` · [字段定义](../../DATASET.md)*
