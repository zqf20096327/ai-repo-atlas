# cheaper-inference/OmniCopilot

⭐ 255 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cheaper-inference/OmniCopilot) · [官网](https://github.com/diegosouzapw/OmniRoute) · 个人维护

**把 OmniRoute 数百模型接入 Copilot Chat 的 VS Code 扩展**

VS Code 扩展，将自托管 AI 路由 OmniRoute 服务的模型接入原生 Copilot Chat 的模型选择器，无需新 UI。支持 agent 模式、工具调用、MCP、视觉附件、思维链流式展示、combo 自动回退与按模型价格/上下文显示；密钥存于 OS keychain，UI 含 42 种语言。需先运行 OmniRoute 服务器（npm 全局安装），可选托管 API 但提示与代码会发往上游。VS Code 1.122 起无需 Copilot 订阅即可使用。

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

- 接入 VS Code 原生 language-model provider API，保留 agent 模式、工具调用与 MCP
- 模型选择器内显示价格、上下文窗口与 combo 回退策略
- 一条命令为 Codex CLI、Claude Code、Cline、Cursor 等生成配置
- API key 存于 OS keychain，工作区可独立配钥

## 适用场景

- 在已有的 Copilot Chat 中使用自选/免费层模型
- 无需 Copilot 订阅搭建带 agent 模式的 AI 聊天
- 团队按项目用不同 key 并按工作区分组用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Don't replace Copilot — power it up.** No new sidebar to learn, no new chat UI. This extension drops every model 
> L35: - **Every model, one picker.** OmniRoute unifies hundreds of providers (OpenAI-compatible, Anthropic, Gemini, Ollam
> L36: - **Agent mode, tool calling, MCP, instructions — all of it still works.** This plugs into VS Code's native languag

## 星数曲线

```mermaid
xychart-beta
    title "cheaper-inference/OmniCopilot 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 210 --> 259
    line [214, 219, 221, 223, 227, 228, 230, 233, 234, 237, 239, 240, 241, 243, 244, 245, 248, 250, 251, 255]
```

2026-12-01 214 → 2026-12-30 255（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f4f4f1d6361d` · [字段定义](../../DATASET.md)*
