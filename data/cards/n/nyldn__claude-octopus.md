# nyldn/claude-octopus

⭐ 4,521 · Shell · MIT · 推送 2026-11-29 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**给 Claude Code 用户加多模型共识审查的多 LLM 编排插件**

以 Claude Code 插件形式安装的多模型编排工具，支持接入 Codex、Copilot、Ollama、OpenRouter 等十二个外部 provider，在多个 AI 模型间运行同一研究、设计或编码任务，用 75% 共识门标记分歧。包含 31 个 persona、56 个 slash 命令、64 个 skill，默认休眠，仅在显式调用 /octo:* 时激活；跨会话持久记忆依赖 claude-mem 等外部记忆组件。要求 Claude Code v2.1.14+，Linux/macOS 原生运行，Windows 需 WSL。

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

- 接入 12 个外部 provider，75% 共识门在发布前标记模型分歧
- 31 个 persona、56 个命令、64 个 skill 的工作流模块
- 默认休眠，仅显式 /octo:* 调用激活；零外部 provider 也可启动
- 支持 Claude Code、Codex、Cursor（MCP）、OpenCode 等宿主

## 适用场景

- 发布代码前用多个模型交叉审查找出盲点
- 为架构设计或调试任务收集多个模型的不同意见
- 用 Dark Factory 模式从规格说明自动跑完整交付流水线

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity C
> L5: **Claude-native first, Octopus for escalation.** Use Claude-native `/init`, `/review`, and `/security-review` when C
> L17: 🐙 **Research, build, review, and ship — with twelve external providers checking the host's work.** Claude-native ha

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 4278 --> 4543
    line [4316, 4325, 4330, 4336, 4346, 4350, 4300, 4413, 4429, 4433, 4436, 4441, 4442, 4445, 4452, 4464, 4471, 4473, 4482, 4484, 4485, 4492, 4502, 4506, 4512, 4517, 4521]
```

2026-10-28 4,316 → 2026-11-30 4,521（+205）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `22450e704308` · [字段定义](../../DATASET.md)*
