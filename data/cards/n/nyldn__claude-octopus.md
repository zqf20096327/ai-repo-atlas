# nyldn/claude-octopus

⭐ 4,554 · Shell · MIT · 推送 2026-12-08 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**Claude Code 多模型协同插件：让多个模型交叉审查同一任务**

以 Claude Code 为主宿主的插件，支持接入 12 个外部模型提供方（Codex、Copilot、Ollama、OpenRouter、Qwen 等），在用户显式调用 /octo:* 命令时让多个模型对同一研究、设计或编码任务给出意见，并以 75% 共识门标注分歧。默认不介入普通请求；含 31 个角色化 agent、56 个命令、64 个技能，支持跨会话持久记忆与 Dark Factory 自主流水线模式。要求 Claude Code v2.1.14+，Linux/macOS 原生运行，Windows 需经 WSL 或 SSH。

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

- 接入 12 个外部模型提供方，内置 Claude Code 主宿主，零外部提供方即可启动
- 75% 共识门在交付前标记多模型分歧
- 31 个角色化 agent、56 个命令、64 个可复用技能模块
- 支持 Claude Code、Codex CLI、Cursor（MCP）、OpenCode、Factory Droid 等多种宿主安装

## 适用场景

- 交付代码前用多个模型交叉审查以暴露分歧
- 让多个模型对同一架构或设计问题给出对比意见
- 在 Claude Code 中按任务选用专门工作流（架构、调试、TDD）

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity C
> L17: 🐙 **Research, build, review, and ship — with twelve external providers checking the host's work.** Claude-native ha
> L25: 🐙 **31 specialized personas** (role-specific AI agents like security-auditor, backend-architect), **56 commands** (

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4400 --> 4558
    line [4413, 4429, 4433, 4436, 4441, 4442, 4445, 4452, 4464, 4471, 4473, 4482, 4484, 4485, 4492, 4502, 4506, 4512, 4517, 4521, 4522, 4526, 4533, 4542, 4541, 4545, 4545]
```

2026-11-08 4,413 → 2026-12-08 4,545（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4a3dee8831c5` · [字段定义](../../DATASET.md)*
