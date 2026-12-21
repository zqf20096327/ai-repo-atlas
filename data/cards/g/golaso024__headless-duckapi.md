# golaso024/headless-duckapi

⭐ 20 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/golaso024/headless-duckapi) · 个人维护

**把 duck.ai 免费模型转成 OpenAI 兼容 API 和 Telegram/Discord 机器人**

通过纯 JS 实现的 duck.ai 协议（含 antibot 挑战求解器）访问 DuckDuckGo 免费模型，提供三种形态：Telegram 机器人（流式回复、/img 生图、图片识别、网页搜索开关、SQLite 会话记忆）、OpenAI 兼容 HTTP API（/v1/chat/completions，无需密钥的 duck.ai 配额）、终端 CLI，另有 Discord 机器人入口。无付费、无 GPU，需要自备 Telegram/Discord bot token 或仅用 API 模式；duck.ai 按 IP 风控，支持转发代理。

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

- 纯 JS 实现 duck.ai 协议与 antibot 挑战求解，无 API key、无 GPU
- OpenAI 兼容端点：/v1/chat/completions、/v1/models，支持流式与旧模型别名解析
- Telegram 机器人支持流式聊天、生图、图片识别、网页搜索与 Mini App 设置页
- CLI 支持 /duo 双模型对照问答与 SOCKS5/HTTP 转发代理（fail-closed）

## 适用场景

- 把 duck.ai 免费模型接入支持 OpenAI API 的现有客户端
- 搭建 Telegram/Discord 聊天机器人提供流式对话与生图
- 在终端里用 CLI 与多个模型交互对话

## 场景标签

`模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A Telegram bot and an OpenAI-compatible API on DuckDuckGo's free duck.ai models.
> L43: - **`api.js`** — an optional Telegram-free entrypoint: the same `bot/lib/duckai.js` protocol client behind an OpenA
> L88: Since v1.1.0 the same pure-JS duck.ai protocol is also exposed as an **OpenAI-compatible HTTP API** — zero Telegram

## 星数曲线

```mermaid
xychart-beta
    title "golaso024/headless-duckapi 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-16", "2026-12-21"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-22 18 → 2026-12-21 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `51e22ae13961` · [字段定义](../../DATASET.md)*
