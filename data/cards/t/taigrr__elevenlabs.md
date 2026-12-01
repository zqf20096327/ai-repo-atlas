# taigrr/elevenlabs

⭐ 69 · Go · 0BSD · 推送 2026-11-28 · [GitHub](https://github.com/taigrr/elevenlabs) · [官网](https://pkg.go.dev/github.com/taigrr/elevenlabs) · 个人维护

**ElevenLabs API 的非官方 Go 客户端，提供语音合成等接口**

为 elevenlabs.io API 提供惯用的 Go 语言接口，参照官方 TypeScript SDK 设计：端点按服务分组（TextToSpeech、Voices、History 等），每次调用接受 context.Context。覆盖文本转语音、语音转文本、音效生成、音乐、配音、翻译、发音词典、会话式 AI（含电话、MCP）、WebSocket 实时流与 Webhook 签名校验；含自动重试与指数退避。非官方库，与 ElevenLabs 无隶属关系，使用前需自有账号与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | 0BSD |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按服务分组调用官方 TypeScript SDK 同构的 API 端点
- 支持 WebSocket 实时语音流式输入/输出与实时转写
- Webhook 签名验证与 408/409/429/5xx 自动指数退避重试
- 覆盖配音、翻译、音乐、发音词典、会话式 AI 等多类端点

## 适用场景

- 在 Go 服务中调用 ElevenLabs 生成语音或音效
- 为语音机器人接入实时流式转写与会话式 AI
- 构建对接 ElevenLabs 电话外呼的应用

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L18: This Go client provides an idiomatic interface to the elevenlabs.io API.
> L19: It is modeled on the official TypeScript SDK: endpoints are grouped into services such as `client.TextToSpeech`, `c

## 星数曲线

```mermaid
xychart-beta
    title "taigrr/elevenlabs 星数(近 2 点)"
    x-axis ["2026-10-29", "2026-12-01"]
    y-axis "stars" 68 --> 70
    line [69, 69]
```

2026-10-29 69 → 2026-12-01 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2c8720b570d5` · [字段定义](../../DATASET.md)*
