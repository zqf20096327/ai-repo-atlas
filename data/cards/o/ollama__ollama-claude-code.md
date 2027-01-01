# ollama/ollama-claude-code

⭐ 17 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ollama/ollama-claude-code) · 组织维护

**让 Claude Code 接入并使用 Ollama 模型的插件**

Ollama 官方发布的 Claude Code 插件，在终端与 Claude Desktop 中通过 Claude Code 使用 Ollama 本地或云端模型。提供 /ollama 命令族切换三种模式：Subagents（默认，主对话用 Claude、子代理用 Ollama）、Full（两者均用 Ollama）、Off。内置模型浏览选择器，桌面端最多列出 64 个模型；每个会话记忆模式、模型与 Ollama 地址。需要 Claude Code v2.1.337 及以上版本和 Claude 账户；组织托管安装需管理员在托管设置中批准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /ollama 命令在 Subagents/Full/Off 三种模式间切换
- 内置本地与云端模型选择器，桌面端最多列出 64 个模型
- 每个会话记忆模式、模型、effort 与 Ollama 地址
- 提供 claude plugin install/uninstall 一条命令安装与卸载

## 适用场景

- 在 Claude Code 里用本地 Ollama 模型驱动子代理任务
- 整个对话完全切换到 Ollama 托管的模型
- 组织环境下通过托管设置统一启用该插件

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Ollama models in Claude Code, in the terminal and Claude Desktop.
> L9: You need Claude Code v2.1.337 or later, a Claude account, and a local or remote Ollama server.
> L25: |**Subagents** (default)|`/ollama subagent`|Claude|Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "ollama/ollama-claude-code 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-12-21 14 → 2027-01-01 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `177ddeb6678a` · [字段定义](../../DATASET.md)*
