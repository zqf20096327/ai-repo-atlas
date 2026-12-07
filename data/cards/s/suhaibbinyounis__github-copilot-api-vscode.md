# suhaibbinyounis/github-copilot-api-vscode

⭐ 137 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/suhaibbinyounis/github-copilot-api-vscode) · [官网](https://copilot-api.suhaib.in) · 个人维护

**开发者工具：将 GitHub Copilot 等模型封装为本地 OpenAI 兼容 API**

一个 VS Code 扩展，在本地启动 API 服务器（默认 localhost:3030），将 VS Code 中注册的 AI 模型（GitHub Copilot、Gemini Code Assist、Ollama 扩展及任何 vscode.lm 扩展）自动发现并暴露为 OpenAI 兼容端点。提供 /v1/chat/completions、/v1/messages（Anthropic 兼容）、/v1beta 生成端点（Gemini 兼容）、模型列表、工具与 MCP 端点，支持流式输出与多模型路由。依赖 VS Code 1.95+ 与已登录的 Copilot Chat 扩展，VS Code 需保持运行。请求在本机处理，提示词不离开本机；遥测匿名且可关闭。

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

- 自动发现 VS Code 中注册的所有 AI 模型并暴露于 GET /v1/models
- 提供 OpenAI、Anthropic、Gemini 三种兼容端点，支持流式输出
- 暴露 /v1/tools 与 MCP 端点，可列出并调用工具
- 支持 API key 认证、Host/Origin 校验及 Cloudflare Tunnel 公网访问

## 适用场景

- 让 Cursor/LangChain/Aider 等 OpenAI 兼容工具使用 Copilot 订阅内的模型
- 本地运行 LangChain/AutoGPT/CrewAI agent 而不额外购买 API key
- 将 Copilot 模型接入 WhatsApp/Telegram/Discord/Slack 机器人
- 通过隧道在手机等外部设备上访问本地 API

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: GitHub Copilot API Gateway
> L5:  Use GitHub Copilot, Gemini, Ollama & any VS Code AI — like any other API.
> L6:  One extension. Zero API keys. Auto-discovers every model. Works with LangChain, Cursor, Aider, and 50+ tools.
> L97: This gateway **auto-discovers all AI models** registered in VS Code — not just Copilot.

## 星数曲线

```mermaid
xychart-beta
    title "suhaibbinyounis/github-copilot-api-vscode 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 127 --> 138
    line [128, 131, 132, 134, 135, 136, 137, 137]
```

2026-11-07 128 → 2026-12-07 137（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `145c93243415` · [字段定义](../../DATASET.md)*
