# gambit-agent/Gambit

⭐ 43 · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gambit-agent/Gambit) · [官网](https://gambit-docs.vercel.app) · 组织维护

**终端里的编码 agent harness：任意模型、多 agent 协作与文件级撤销**

Gambit 是一个不到 20 MB 的终端程序，读取并编辑代码、运行命令、把工作交给其他 agent，模型由用户选择。支持 OpenRouter/OpenAI/Anthropic/Bedrock 及本地 LM Studio/Ollama；可启动共享任务清单的多 agent 团队（swarm）。权限从全部询问到全部自动，可按命令/文件设规则，可选第二模型预审与 Linux 沙箱；Esc Esc 连同文件改动一起撤销。agents/commands/skills 为 Markdown 文件，插件用 Lua，hooks 与 MCP 配置为 JSON；提供 /import 从 Claude Code 迁移，支持 gambit -p 脚本模式、ACP 编辑器接入与 GitHub Actions。Windows 上需已装 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任意模型接入：OpenRouter/OpenAI/Anthropic/Bedrock 或本地 LM Studio/Ollama
- 多 agent swarm：共享任务清单、互相通信、数量随机器资源扩展
- 权限体系：规则约束命令/文件/站点，第二模型预审，Linux/WSL 沙箱
- Esc Esc 撤销消息及其文件改动；/review 自检式代码审查

## 适用场景

- 在终端用自然语言让 agent 修 bug、跑测试、写提交信息
- 启动多 agent 团队做安全审查或大规模重构
- 在 GitHub Actions 中对 pull request 做自动审查
- 通过 ACP 在 Zed 等编辑器中调用 agent

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L12: Gambit reads and edits your code, runs commands, and hands work to other agents, with the model you choose. It is o
> L14: - **Any model.** OpenRouter, OpenAI, Anthropic, ChatGPT Plus/Pro, Z.AI Coding Plan, Amazon Bedrock, or your own com
> L20: - **Yours to shape.** Agents, commands and skills are Markdown files. Plugins are Lua, and hooks, rules and MCP ser

## 星数曲线

```mermaid
xychart-beta
    title "gambit-agent/Gambit 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 46
    line [13, 41, 43]
```

2026-12-30 13 → 2027-01-01 43（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1f286b4ab81a` · [字段定义](../../DATASET.md)*
