# MichaelLod/byoky

⭐ 19 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/MichaelLod/byoky) · [官网](https://byoky.com) · 个人维护

**给开发者的本地 API 密钥钱包：应用经批准调用 LLM，密钥不出设备**

Byoky（Bring Your Own Key）是一个 AI API 密钥管理钱包，提供浏览器扩展与 iOS/Android 应用。用户将各提供商的 API 密钥加密存储在本机（AES-256-GCM，PBKDF2 派生），应用以类 MetaMask 的方式请求授权后，由钱包代理其 LLM 调用，应用只获得每会话令牌而非真实密钥。支持跨提供商请求体/响应体/SSE 流的翻译转发、按应用分组切换凭据、消费上限与本地审计日志。无服务器、无云同步；集成方式包括 npm SDK、localhost bridge 与用户自托管 WebSocket 中继。应用仅能调用推理与模型列表端点，不含 Files/Batches/Assistants API。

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

- 密钥经 AES-256-GCM 加密存储于设备，应用只拿到每会话令牌
- 跨提供商路由：Anthropic/OpenAI/Gemini/Cohere 请求体、响应体与 SSE 流互译
- 支持 15 家提供商，含 Ollama 与 LM Studio 本地模型
- Claude Pro/Max setup token 可作为 Anthropic 凭据，经由本地 bridge 处理

## 适用场景

- 给多个应用统一托管 AI API 密钥，避免逐个粘贴密钥
- 按应用设置消费上限并随时一键撤销授权
- CLI/桌面工具与后端经 bridge 或自托管 WebSocket 中继调用 LLM 而不接触密钥

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Byoky** (Bring Your Own Key) is a wallet for your AI credentials: a browser extension plus iOS and Android apps. 
> L20: - **No servers.** No accounts, no cloud sync, no relay. Byoky doesn't run anything that sits between you and your p
> L173: The SDK provides `createFetch()`, a drop-in `fetch` replacement that routes through the wallet. It works with **an

## 星数曲线

```mermaid
xychart-beta
    title "MichaelLod/byoky 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-10", "2026-12-21", "2026-12-25"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-11-26 16 → 2026-12-25 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e12cd2c31d44` · [字段定义](../../DATASET.md)*
