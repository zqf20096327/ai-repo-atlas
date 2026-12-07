# deepgram/deepgram-js-sdk

⭐ 291 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/deepgram/deepgram-js-sdk) · [官网](https://developers.deepgram.com) · 组织维护

**Deepgram 官方 JS/TS SDK：在应用中接入语音识别、TTS 与语音 Agent API**

Deepgram 官方 JavaScript/TypeScript SDK，封装其语音识别（STT）、文本转语音（TTS）、语言理解与 Voice Agent API。提供 REST 方法封装与流式 WebSocket 客户端，覆盖 Listen v1/v2、Speak v1/v2（Flux）与 Agent v1 服务，支持 API key 与 access token 认证、环境变量自动发现、自托管服务器 baseUrl 指向、async iterable 消费、AbortSignal 取消与 TypeScript 类型导出。可在 Node.js 18+ 与现代浏览器运行；浏览器 REST 调用需代理服务器。MIT 许可。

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

- 覆盖 STT、TTS、文本分析与 Voice Agent 的统一客户端
- 流式 WebSocket 客户端支持 async iterable、using 释放与 AbortSignal 取消
- 支持 API key/access token 认证与自托管服务器 baseUrl 配置
- 浏览器 CDN 引入可用，WebSocket 功能可直连

## 适用场景

- 在 Node 应用中转录实时音频流或录音文件
- 为应用添加文本转语音能力
- 构建交互式语音 Agent 并处理函数调用回传
- 浏览器端实现实时转写（REST 走代理）

## 场景标签

`语音 Agent` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L8: The official JavaScript/TypeScript SDK for Deepgram's automated speech recognition, text-to-speech, and language und
> L22: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "deepgram/deepgram-js-sdk 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 276 --> 292
    line [277, 285, 286, 285, 286, 289, 290, 291, 291]
```

2026-11-07 277 → 2026-12-07 291（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `224be857fb5f` · [字段定义](../../DATASET.md)*
