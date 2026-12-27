# vahapogut/free-antigravity-cli

⭐ 32 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/vahapogut/free-antigravity-cli) · [官网](https://www.npmjs.com/package/free-antigravity-cli) · 个人维护

**为官方 agy CLI 包装接入自定义 LLM 提供商的本地代理工具**

一个 Node.js CLI 包装器：启动本地 HTTP 代理（默认端口 50998），拦截官方 Antigravity CLI（agy）的 fetchAvailableModels 调用并注入自定义模型定义，同时对 agy 二进制做定点补丁使其请求经代理路由。支持 OpenAI、Anthropic、Ollama、OpenRouter 等及任何 OpenAI 兼容提供商，模型经 models.json 配置，密钥启动时加密存储。前置条件：Node.js >= 18、已安装官方 agy 并登录 Antigravity 桌面端（本工具无自有登录流程），Gemini 请求仍走用户 Google 账号配额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地代理注入自定义模型到 agy 模型列表，保留原生 CLI 体验
- 支持 14 类提供商与任意 OpenAI 兼容后端（含 Ollama/llama.cpp/LM Studio 本地运行时）
- agent-models.json 可按子代理类型将后台请求路由到自定义模型（opt-in）
- 二进制补丁仅重定向单一端点，提供 antigravity restore 恢复原版

## 适用场景

- 在官方 agy CLI 中使用自己的 OpenAI/Anthropic API key
- 通过 Ollama 使用本地模型驱动 agy 编码代理
- 将 agy 的子代理/后台请求路由到指定自定义模型以避开 Gemini 配额限制

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Open Source Community Edition** — Wraps the official Antigravity CLI (`agy`) with custom AI model support.
> L32: The CLI is a thin wrapper: it starts a local HTTP proxy that intercepts `fetchAvailableModels` API calls, injects y
> L77: ## Supported Providers

## 星数曲线

```mermaid
xychart-beta
    title "vahapogut/free-antigravity-cli 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-27"]
    y-axis "stars" 17 --> 33
    line [18, 20, 21, 22, 23, 24, 26, 27, 28, 29, 30, 31, 32, 32]
```

2026-11-28 18 → 2026-12-27 32（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `533252222894` · [字段定义](../../DATASET.md)*
