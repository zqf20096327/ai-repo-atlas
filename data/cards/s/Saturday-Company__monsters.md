# Saturday-Company/monsters

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Saturday-Company/monsters) · [官网](https://getmonsters.dev) · 组织维护

**本地优先的多 agent 桌面应用：主管派活给一组小 agent**

Electron 桌面应用，运行于 Linux/Windows/macOS：一个主管 agent 规划并向并行的小 agent（"monsters"）分派任务，产出可撤销的"回执"。知识存放于 Obsidian 兼容的 Markdown 库，每次改动为一个 git commit。自带模型接入（OpenRouter/Anthropic/OpenAI/Google/Mistral/Groq 密钥、Ollama/LM Studio 本地）、MCP 应用连接、支出限额与一键 Stop 终止键。当前状态为 alpha 0.1.0，文档以英文为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 主管向并行 agent 分派任务并核验完成，产出可撤销回执
- 多模型接入：OpenRouter/Anthropic/OpenAI/Groq 等，本地 Ollama 与 LM Studio
- Obsidian 兼容 Markdown 笔记库，每次 agent 编辑为一个可撤销 git commit
- Activity 日志、支出限额与 Stop 键全面控制，密钥存于系统 keychain

## 适用场景

- 在桌面上让一组 agent 并行协作完成项目
- 用已有的 Claude/ChatGPT 订阅驱动本地 agent
- 通过 Telegram 或 SSH 远程与 agent 对话

## 场景标签

`多智能体` `AI 助手` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A local-first, provider-agnostic agentic hub: a squad of small AI agents ("monsters") that work on your own comput
> L10: in Activity, and one **Stop** key halts all work at once. It is a desktop app for Linux, Windows and macOS, and you
> L32: - **A squad, not a chatbot.** Your lead plans the work, delegates it to the other monsters in parallel and checks t

## 星数曲线

```mermaid
xychart-beta
    title "Saturday-Company/monsters 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-04 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `6dcce45aa683` · [字段定义](../../DATASET.md)*
