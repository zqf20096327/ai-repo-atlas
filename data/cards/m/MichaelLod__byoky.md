# MichaelLod/byoky

⭐ 19 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/MichaelLod/byoky) · [官网](https://byoky.com) · 个人维护

**AI API 密钥钱包：密钥留在本机，应用经授权代理调用**

Byoky（Bring Your Own Key）是一个 AI 凭证钱包，提供浏览器扩展（Chrome/Firefox/Safari）与 iOS/Android 应用。用户在各设备上一次性录入 API 密钥，密钥以 AES-256-GCM 加密存储于本机；应用通过 SDK、bridge 或钱包内浏览器连接，经用户审批后由钱包代理其 LLM 调用，应用仅获得临时会话 token。支持 15 个提供商，提供跨提供商请求/响应/SSE 转换、消费上限、审计日志、备份导入导出。无服务器、无云端同步，Claude Pro/Max 订阅不被支持。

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

- 密钥加密存储于本机，应用只获得 per-session token，钱包代理 LLM 调用
- 跨提供商路由：Anthropic/OpenAI/Gemini/Cohere 的请求体、响应体与 SSE 流互译
- 支持 15 个提供商（含 Ollama、LM Studio 本地模型）及 CLI/桌面/后端多条接入路径
- 消费上限、审计日志、自动锁死、生物识别解锁与加密备份文件

## 适用场景

- 让应用接入用户自带 API 密钥而无需用户粘贴密钥
- 管理多个应用对各家 LLM API 的访问与消费额度
- 在 Claude 应用组额度用尽或提供商故障时自动切换备用密钥

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Byoky** (Bring Your Own Key) is a wallet for your AI credentials: a browser extension plus iOS and Android apps. 
> L18: - **One wallet, every provider.** Anthropic, OpenAI, Gemini, Mistral and nine more, plus local models through Ollam
> L173: Byoky uses a **proxy model**: keys never leave the wallet, and every integration path ends at a wallet on the user

## 星数曲线

```mermaid
xychart-beta
    title "MichaelLod/byoky 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-10", "2026-12-21", "2026-12-26"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-11-27 16 → 2026-12-26 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `38d689677684` · [字段定义](../../DATASET.md)*
