# autohandai/code-cli

⭐ 227 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/autohandai/code-cli) · [官网](https://www.autohand.ai/code/) · 组织维护 · 中文 README

**终端内运行的 AI 编程 Agent：读代码、规划并执行修改**

以 CLI 形式运行的终端原生 AI 编程 Agent：读取项目上下文、生成改动计划、编辑文件、执行 shell 命令与测试，并在高风险操作前请求确认。支持交互式 REPL（斜杠命令、文件提及、技能包、权限模式）与非交互式命令模式（CI/CD 中以 JSON 流输出事件）。提供多 Provider 接入（含本地模型与自带 API key）、Git 自动提交、从 Claude Code 导入既有配置，以及 VS Code 扩展、Zed/ACP 集成与多语言 Agent SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端内规划—编辑—执行—测试的 Agent 循环，高风险操作前请求确认
- 15+ Provider 接入，含 Anthropic、OpenRouter、Bedrock、DeepSeek 与本地 Ollama/llama.cpp/MLX
- autohand import claude 导入 Claude Code 的设置、技能、钩子与会话
- 命令模式输出 JSON 事件流，适用于 CI/CD 与脚本

## 适用场景

- 在终端用自然语言描述目标，让 Agent 规划并修改代码库
- 在 CI/CD 中以 --prompt 跑单条指令并消费 JSON 事件流
- 从 Claude Code 迁移既有配置到本工具
- 通过 VS Code/Zed 等 ACP 兼容编辑器调用 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **A fast, self-improving terminal-native AI coding agent for planning, reflecting, remembering, editing, testing, a
> L34: - **Multi-Provider Support**: Free Fantail model with an Autohand account, or 15+ providers incl. Anthropic, OpenAI
> L12: Autohand Code CLI is a fast, terminal-native AI coding agent that lives where you already work. It reads project co

## 星数曲线

```mermaid
xychart-beta
    title "autohandai/code-cli 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 218 --> 228
    line [219, 220, 219, 220, 222, 224, 225, 226, 227, 227]
```

2026-11-24 219 → 2026-12-23 227（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `9aa8b9fa25c2` · [字段定义](../../DATASET.md)*
