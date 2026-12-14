# deepgram/deepgram-js-sdk

⭐ 291 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/deepgram/deepgram-js-sdk) · [官网](https://developers.deepgram.com) · 组织维护

**为开发者提供 Deepgram 语音识别与语音合成 API 的 JS SDK**

Deepgram 官方的 JavaScript/TypeScript SDK，封装其语音识别（STT）、语音合成（TTS）、语言理解与 Voice Agent API。提供 REST 客户端与流式 WebSocket 客户端两类接口，支持实时转写、文件转写、文本生成语音、情感/话题/意图分析和语音 agent 会话；包含自动重连策略、KeepAlive、异步迭代器、using 释放、AbortSignal 取消、API Key/Access Token 双认证及浏览器代理方案。要求 Node.js 18+，浏览器端 REST 调用需自建代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 安装:github 包 `release-assets` 月下载无数据

## 能力要点

- 封装 Deepgram STT/TTS/Language Understanding/Voice Agent 五类服务的 REST 与 WebSocket 客户端
- 流式连接支持异步迭代、using/await using 作用域释放与 AbortSignal 取消
- 支持 API Key 与 Access Token 两种认证，凭据可从环境变量自动发现
- 自托管服务器可通过 baseUrl 与 auth:false 接入

## 适用场景

- 在 Node.js 应用中接入实时语音转写
- 构建基于 Deepgram Voice Agent 的对话式语音应用
- 将预录音频文件批量转写为文本
- 在网页中通过 WebSocket 做直播转写与实时语音合成

## 场景标签

`语音识别` `语音合成` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L8: The official JavaScript/TypeScript SDK for Deepgram's automated speech recognition, text-to-speech, and language und
> L22: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "deepgram/deepgram-js-sdk 星数(近 8 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-14"]
    y-axis "stars" 284 --> 292
    line [285, 286, 285, 286, 289, 290, 291, 291]
```

2026-11-15 285 → 2026-12-14 291（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `df3a692106d1` · [字段定义](../../DATASET.md)*
