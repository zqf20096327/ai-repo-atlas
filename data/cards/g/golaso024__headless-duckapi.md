# golaso024/headless-duckapi

⭐ 21 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/golaso024/headless-duckapi) · [官网](https://golaso024.github.io/headless-duckapi/) · 个人维护

**把 duck.ai 免费模型封装为 OpenAI 兼容 API 与多端客户端**

将 DuckDuckGo duck.ai 的免费模型（GPT/Claude/Mistral/Gemma 等）转换为 OpenAI 兼容 API，同一核心库派生四种形态：HTTP API、Telegram bot、终端 CLI 和 Wear OS/Android 应用。核心为纯 JS 实现的 duck.ai 协议（约 68 KB、零运行时依赖），内含在手写浏览器 mock 中运行混淆 JS 的挑战求解器。支持流式输出、图像生成、图片视觉理解、SQLite 会话记忆与代理路由；API 提供 per-key 速率限制与模型别名映射。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 JS 实现 duck.ai 未公开协议，零运行时依赖，无需无头浏览器
- OpenAI 兼容端点（/v1/chat/completions 等），旧模型 ID 自动映射
- 同一核心四种运行形态：API / Telegram bot / CLI / Wear OS APK
- 挑战 token 缓存与反爬对策（避免 418/429），支持 HTTP(S)/SOCKS5 代理

## 适用场景

- 无需 API key 为现有 OpenAI 客户端接入免费模型
- 搭建基于 duck.ai 模型的 Telegram 聊天机器人
- 在终端用 CLI 对比两个模型家族的回答
- 在手表上通过语音与 OpenAI 兼容服务端对话

## 场景标签

`模型网关` `聊天机器人` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An OpenAI-compatible API, Telegram bot, CLI &amp; Wear OS app on DuckDuckGo's free duck.ai models.
> L13: > **headless-duckapi** turns duck.ai (free models from DuckDuckGo — no API key, no account) into an **OpenAI-compat
> L19: |**OpenAI-compatible API**|`node api.js`|No|`/v1/chat/completions`, `/v1/models`, `/v1/audio/speech`, Duo Piper TTS

## 星数曲线

```mermaid
xychart-beta
    title "golaso024/headless-duckapi 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-31", "2027-01-02"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-12-04 19 → 2027-01-02 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `544793daf750` · [字段定义](../../DATASET.md)*
