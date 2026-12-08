# nyldn/claude-octopus

⭐ 4,545 · Shell · MIT · 推送 2026-12-06 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**给 Claude Code 用户提供多模型交叉审查的插件：比对分歧再交付**

以 Claude Code 为主宿的插件，同时可装到 Codex CLI、Cursor（经 MCP）、OpenCode、Factory Droid。默认休眠，仅当用户显式调用 /octo:* 命令时激活；接入最多 12 个外部模型服务，在研究与编码任务上做多模型对抗审查，75% 共识门标记分歧。含 31 个角色 persona、56 个斜杠命令、64 个技能模块，支持会话间持久记忆与 Dark Factory 自动流水线。要求 Claude Code v2.1.14+，原生支持 Linux/macOS，Windows 需经 WSL 或 SSH。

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

- 接入 12 个外部模型服务，多模型意见分歧经 75% 共识门标记
- 默认休眠、显式 /octo:* 才激活，普通请求不路由到 Octopus
- 31 persona / 56 命令 / 64 技能的工作流模块体系
- 支持 claude-mem、agentmemory、deja-vu 跨会话持久记忆

## 适用场景

- 交付前让多个模型交叉审查代码，暴露单一模型的盲点
- 按任务选用架构、调试、TDD 等专用工作流
- 输入 spec 后由 Dark Factory 自动跑完研发交付流水线
- 在 Codex、Cursor、OpenCode 等不同宿主中复用同一套技能

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a2b8f374d9d3` · [字段定义](../../DATASET.md)*
