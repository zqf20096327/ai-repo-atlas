# Kernel-Hunter/vesper

⭐ 14 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Kernel-Hunter/vesper) · 个人维护 · 中文 README

**终端与桌面的开源编程 agent：读项目、改代码、跑测试、可撤销**

提供桌面应用与终端命令两种形态的编程 agent：读取项目、编辑文件、运行测试，每次改动前先请求确认，一条 undo 可回退变更并覆盖 git 仓库中的命令效果。支持 14 个云厂商（自带 key，含免费模型）与本地模型（Ollama、LM Studio 等），要求模型能调用工具。提供 diff 审查、规则与 auto-edit 沙箱模式（macOS/Linux bubblewrap）、上下文占用视图、插件与 MCP 支持，且兼容为 Claude Code 制作的插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次改动先确认，一条 undo 回退文件与命令变更
- 14 个云厂商自带 key + Ollama/LM Studio 本地模型
- auto-edit 模式下命令在沙箱运行（macOS/Linux bubblewrap）
- 为 Claude Code 制作的插件、agents 与 MCP 服务器可在此使用

## 适用场景

- 让 agent 定位并修复失败的测试
- 从改动直接生成提交并开 pull request
- 用本地模型在终端跑编程 agent
- 从 Telegram、编辑器或定时任务调用 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **An open source coding agent for your desktop and your terminal, with any model you like.**
> L9: Vesper reads your project, edits files and runs your tests. It asks before every change unless
> L83: |OpenAI, Claude, Gemini, DeepSeek, Mistral, Groq, OpenRouter, Grok, Together AI, Fireworks AI, Cerebras, NVIDIA NIM

## 星数曲线

```mermaid
xychart-beta
    title "Kernel-Hunter/vesper 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 15
    line [6, 13, 14, 14]
```

2026-12-10 6 → 2027-01-02 14（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5ae486b98b10` · [字段定义](../../DATASET.md)*
