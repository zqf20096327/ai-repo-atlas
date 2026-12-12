# nyldn/claude-octopus

⭐ 4,564 · Shell · MIT · 推送 2026-12-12 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**为 Claude Code 用户接入多模型共识审查的工作流插件**

Claude Code 插件（也可安装到 Codex CLI、Cursor IDE、OpenCode、Factory Droid），在宿主 AI 编码环境外挂 31 个角色 persona、56 个命令、64 个技能，默认休眠，通过显式 /octo:* 命令启动。核心机制：可接入最多 12 个外部模型提供方对同一任务做多模型研究/审查/辩论，以 75% 共识门标记分歧；支持 Dark Factory 自动流水线、跨会话持久记忆。需要 Claude Code v2.1.14+，Linux/macOS 原生支持，Windows 需经 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入最多 12 个外部模型提供方做同一任务的多模型意见比对
- 75% 共识门在交付前标记模型间分歧
- 31 persona / 56 命令 / 64 技能的工作流模块
- 默认休眠，仅显式 /octo:* 调用；支持跨会话持久记忆

## 适用场景

- 交付前让多个模型交叉审查代码与安全漏洞
- 研究阶段比较不同模型对同一问题的判断分歧
- 在 Claude Code 中按 Double Diamond 流程驱动开发

## 场景标签

`编码 Agent` `代码审查` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity C
> L25: 🐙 **31 specialized personas** (role-specific AI agents like security-auditor, backend-architect), **56 commands** (

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 4429 --> 4576
    line [4441, 4442, 4445, 4452, 4464, 4471, 4473, 4482, 4484, 4485, 4492, 4502, 4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541, 4545, 4554, 4561, 4564]
```

2026-11-13 4,441 → 2026-12-12 4,564（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3ab87c531f99` · [字段定义](../../DATASET.md)*
