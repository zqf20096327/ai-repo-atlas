# nyldn/claude-octopus

⭐ 4,517 · Shell · MIT · 推送 2026-11-28 · [GitHub](https://github.com/nyldn/claude-octopus) · [官网](https://reddit.com/r/ClaudeOctopus/) · 个人维护

**给 Claude Code 等编码代理加装多模型共识校验的插件**

以 Claude Code 插件形式分发的多模型编排工具：默认休眠，用户通过 /octo:* 命令显式触发后，将任务分发给最多十二个外部提供方（Codex、Copilot、Ollama、Qwen、OpenRouter 等），用 75% 共识门槛标记分歧再交付。包含 31 个角色 persona、56 个斜杠命令、64 个技能模块，支持 Dark Factory 全流程自动执行与跨会话持久记忆。同时提供 Codex 插件、Cursor MCP server 与 OpenCode 安装方式。要求 Claude Code v2.1.14+，Windows 需 WSL/SSH，不支持 Git Bash/MSYS2/Cygwin。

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

- 75% 共识门槛：多个模型意见分歧在交付前标记
- 12 个外部提供方集成，零外部提供方也可运行（Claude 内置）
- 31 persona / 56 命令 / 64 技能，显式工作流按需调用专家
- Dark Factory 模式从规格说明自动执行研究-定义-开发-交付流水线

## 适用场景

- 提交代码前让多个模型交叉审查、暴露分歧
- 在 Claude Code 中按任务选择架构、调试、TDD 等工作流
- 把规格说明交给流水线自动跑完开发全流程，人工只审输出

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Every AI model has blind spots. Claude Octopus supports twelve external provider integrations — Codex, Antigravity C
> L17: 🐙 **Research, build, review, and ship — with twelve external providers checking the host's work.** Claude-native ha

## 星数曲线

```mermaid
xychart-beta
    title "nyldn/claude-octopus 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 4279 --> 4538
    line [4309, 4316, 4325, 4330, 4336, 4346, 4350, 4300, 4413, 4429, 4433, 4436, 4441, 4442, 4445, 4452, 4464, 4471, 4473, 4482, 4484, 4485, 4492, 4502, 4506, 4512, 4517]
```

2026-10-27 4,309 → 2026-11-29 4,517（+208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ef3c5d27adc5` · [字段定义](../../DATASET.md)*
