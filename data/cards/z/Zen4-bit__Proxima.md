# Zen4-bit/Proxima

⭐ 1,237 · JavaScript · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/Zen4-bit/Proxima) · [官网](https://www.proximamcp.in/) · 个人维护

**把网页版 AI 会话接入编码工具的本地 MCP 网关**

本地桌面网关（Electron），通过浏览器登录会话或 BYOK 密钥将 ChatGPT、Claude、Gemini、Perplexity 及本地模型作为统一 MCP 端点（127.0.0.1）接入 Cursor、VS Code、Windsurf、Claude Desktop。会话模式复用浏览器 cookies，无需 API key（README 提示可能超出服务商 ToS）；另带自托管 Python agent，可读写文件、运行终端与 Python、控制浏览器与桌面应用，支持分类权限控制与本地 SQLite 记忆。许可证为 Non-Commercial。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Session Routing：复用浏览器登录会话，无需 API key
- BYOK 模式支持 OpenAI/Anthropic/Google/DeepSeek/Groq/xAI 等 11 家及 Ollama、LM Studio 本地后端
- Python agent 提供文件、终端、浏览器、桌面控制及分类权限管理
- 本地记忆系统：facts/lessons/skills/learned fixes/代码索引

## 适用场景

- 让 Cursor 等编辑器调用已登录的网页版模型会话
- 统一多个 AI 订阅账号为单一本地端点
- 通过 MCP 链接让 ChatGPT/Claude 操作本地文件与终端

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L39: Proxima serves as a local development gateway that centralizes and runs all your AI models together on `127.0.0.1`.
> L93: Proxima Agent lets **ChatGPT, Claude, Gemini or any other MCP client work on your own computer**. Turn it on in the

## 星数曲线

```mermaid
xychart-beta
    title "Zen4-bit/Proxima 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-31"]
    y-axis "stars" 1223 --> 1238
    line [1224, 1225, 1228, 1227, 1228, 1229, 1231, 1232, 1230, 1231, 1230, 1229, 1233, 1234, 1236, 1237, 1237]
```

2026-12-01 1,224 → 2026-12-31 1,237（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `51153e98b889` · [字段定义](../../DATASET.md)*
