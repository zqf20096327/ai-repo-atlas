# palindrome-rl/AGENT8088

⭐ 22 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/palindrome-rl/AGENT8088) · [官网](https://palindromerl.com) · 组织维护

**让小模型本地可靠完成任务的 agentic harness**

Palindrome Research Labs 开发的开源 agentic harness，针对小模型上下文溢出、工具调用出错、虚假完成、循环失进度等失败模式，提供上下文预算管理、工具调用修复、验证门完成（VERIFIED/PARTLY 等判定）、回滚与可恢复任务等机制。含 67 个内置工具、40 个技能包、12 个 provider 配置，支持 MCP、子 agent、记忆，提供 CLI、Web UI、聊天网关（Slack/Discord/WhatsApp/Telegram）多种前端。可通过安装脚本装于 macOS/Linux/Windows，支持本地 Ollama 模型（需 ≥16K 上下文）或托管 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 验证门完成：每次改动文件的运行以 harness 自身检查给出 VERIFIED/NOT VERIFIED 等判定
- 67 个内置工具与 40 个技能包，含容错调用解析与混合工具选择
- 上下文预算与压缩、失败回滚、断点续跑等长任务可靠性机制
- CLI/Web/Slack/Discord/WhatsApp/Telegram 多前端，一个引擎

## 适用场景

- 在本地小模型上跑能可靠完成任务的编码/研究 agent
- 无监督 headless 长任务，结束时给出带证据的完成判定
- 通过 Slack/Discord 等聊天网关接入 agent
- Windows WSL 沙箱内做网络隔离的受控执行

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L31: Agent8088 is an open-source agentic harness from Palindrome Research Labs, built to make small local models finish 
> L66:  Use the CLI or web UI, connect local or hosted models, and extend the harness through MCP, skills, sub-agents, and
> L174: The setup wizard stores API keys in `~/.agent8088/.env` rather than `config.txt`. Start with a local Ollama model 

## 星数曲线

```mermaid
xychart-beta
    title "palindrome-rl/AGENT8088 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-14", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 15 --> 23
    line [16, 17, 18, 19, 20, 21, 22, 22]
```

2026-11-25 16 → 2026-12-24 22（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `0b01cfad5102` · [字段定义](../../DATASET.md)*
