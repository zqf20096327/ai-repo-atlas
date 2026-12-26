# Echiiiro453/muse-gateway

⭐ 17 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Echiiiro453/muse-gateway) · [官网](https://github.com/Echiiiro453/muse-gateway#readme) · 个人维护

**将 Muse (Meta) 会话封装为 OpenAI/Anthropic 兼容本地 API 网关**

本地网关，将登录后的 Muse (Meta) 会话暴露为 OpenAI 与 Anthropic 兼容 API，提供原生工具调用、会话隔离与视觉输入，走与官方 Chrome 扩展相同的逆向 Noise XX + protobuf 通道。面向需要在 OpenCode、Claude Code 等客户端中接入 Muse 的开发者。通过浏览器导出的 cookies 认证，默认仅回环监听并强制 API key；状态标注 experimental，依赖 Muse 网页会话本身。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI/Anthropic 双兼容端点（流式与 JSON）
- 原生工具调用：模型经 device_commands/client.invoke 协议发起，非提示词模拟
- 每会话独立 Muse 会话与专用连接，解决并行 invoke 串扰
- 冷启动预热连接与多层反 preamble 机制

## 适用场景

- 让 OpenCode 或 Claude Code 使用 Muse 模型会话
- 以 OpenAI/Anthropic SDK 调用 Muse 并使用本地工具
- 在本地代理中调试 Muse 的工具调用与多模态输入

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Local gateway that exposes a logged-in Muse (Meta) session as an
> L23: |OpenAI-compatible API|`POST /v1/chat/completions` (stream + JSON), `GET /v1/models`|
> L25: |Native tool calling|Model invokes tools through the daemon's `device_commands` / `client.invoke` protocol — no pro

## 星数曲线

```mermaid
xychart-beta
    title "Echiiiro453/muse-gateway 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 18
    line [4, 6, 11, 13, 14, 16, 17, 17]
```

2026-12-16 4 → 2026-12-26 17（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `14cf2cf6a9e0` · [字段定义](../../DATASET.md)*
