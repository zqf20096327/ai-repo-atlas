# ollama/ollama-claude-code

⭐ 16 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ollama/ollama-claude-code) · 组织维护

**让 Claude Code 使用 Ollama 本地/云端模型的插件**

Ollama 官方发布的 Claude Code 插件，通过 claude plugin marketplace 安装后，可在终端和 Claude Desktop 中将 Ollama 的本地或云端模型接入 Claude Code。提供三种模式：Subagents（默认，主对话用 Claude、子代理用 Ollama）、Full（全部用 Ollama）、Off（全部用 Claude），通过斜杠命令切换并按名称选模型，默认使用 Ollama Cloud 上的 Inkling 2 Small 与 Kimi K3.1 Pro。要求 Claude Code v2.1.326 及以上、Claude 账户和 Ollama 服务器；另含企业托管安装审批配置与开发调试说明。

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

- Subagents/Full/Off 三种模式切换 Chat 与 Subagents 的模型来源
- /ollama model MODEL 按名称选择本地或云端模型
- 支持企业 cc-plugin-sec-default 托管安装审批配置
- 提供 claude --debug-file 请求失败调试日志

## 适用场景

- 在 Claude Code 终端里把子代理任务交给 Ollama 模型运行
- 整个对话切换为本地 Ollama 模型驱动
- Claude Desktop 与终端同时通过 Ollama 使用模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Ollama models in Claude Code, in the terminal and Claude Desktop.
> L17: In Claude Code, run `/ollama model` to choose a local or cloud model, then `/ollama full` to use it for the whole c
> L27: By default, **Subagents** uses Inkling 2 Small and **Full** uses Kimi K3.1 Pro. Both run on Ollama Cloud. Once you 

## 星数曲线

```mermaid
xychart-beta
    title "ollama/ollama-claude-code 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-21 14 → 2026-12-26 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fa274fda7f56` · [字段定义](../../DATASET.md)*
