# moeru-ai/unspeech

⭐ 111 · Go · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/moeru-ai/unspeech) · 组织维护 · 中文 README

**统一网关：用 OpenAI 兼容 API 调用多家在线 TTS 服务**

以代理服务形式将多家在线 TTS 供应商封装为统一的 OpenAI 兼容接口（/v1/audio/speech），支持 OpenAI Realtime、Azure AI Speech、Deepgram、阿里云百炼、火山引擎、ElevenLabs 等服务；model 参数以 provider/model 形式路由到对应供应商，Authorization 头自动转换为各供应商的鉴权方式。面向自托管部署的开发者，使用 Go 构建，监听 5933 端口提供 HTTP 服务，采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 /v1/audio/speech 接口对接多家在线 TTS 供应商
- Authorization 头自动转换为供应商对应的鉴权方式（如 xi-api-key）
- 兼容 OpenAI tts-1/gpt-4o-mini-tts 等已下线模型的请求形态并转调 Realtime API
- Go 实现，git clone 源码构建，单二进制运行

## 适用场景

- 用现有 OpenAI 客户端接入多家在线 TTS 服务
- OpenAI TTS 模型下线后保持原有请求格式继续合成语音
- 自托管统一的语音合成 API 网关

## 场景标签

`语音合成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: unSpeech lets you use various online TTS with OpenAI-compatible API.
> L25: The `model` parameter should be provider + model, e.g. `openai/gpt-realtime-2.1-mini`, `elevenlabs/eleven_multiling

## 星数曲线

```mermaid
xychart-beta
    title "moeru-ai/unspeech 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-27", "2027-01-02"]
    y-axis "stars" 109 --> 112
    line [110, 111, 111]
```

2026-12-03 110 → 2027-01-02 111（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `41d4aeeadb45` · [字段定义](../../DATASET.md)*
