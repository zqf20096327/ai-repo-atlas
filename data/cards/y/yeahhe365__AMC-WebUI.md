# yeahhe365/AMC-WebUI

⭐ 927 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/yeahhe365/AMC-WebUI) · [官网](https://all-model-chat.pages.dev/) · 个人维护 · 中文 README

**面向 Gemini 用户的本地优先多模型聊天 WebUI**

基于 React 19 + Vite 的 All-in-one Model Console WebUI，主打 Gemini 原生能力（Thinking、Live API 实时音视频、Deep Search、代码执行、图片生成、TTS 与转写），另提供 OpenAI 兼容标准聊天模式与独立的第三方服务商配置。聊天数据默认存于浏览器 IndexedDB，支持 Docker 双容器（web+api）部署以托管密钥与代理请求，内置 MCP 桥接、Pyodide 浏览器端 Python 沙箱、PWA 安装与日志价格统计。README 声明代理方案定位于受信任自托管环境，公开暴露需自行加鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini 原生模式支持 Live API 双向音视频、Deep Search、代码执行与图片生成
- 浏览器端 Pyodide (WASM) Python 沙箱，按需自动加载 numpy/pandas 等依赖
- 支持 MCP 协议（stdio/SSE/Streamable HTTP）及 Node API 服务端桥接
- Local-First：聊天数据存 IndexedDB，支持 Docker 双容器与服务端托管密钥

## 适用场景

- 在浏览器中集中使用 Gemini 的多模态聊天与实时语音通话
- 自托管部署并让服务端托管 Gemini 密钥、代理请求
- 对话中运行浏览器端 Python 代码并生成图表
- 通过 MCP 接入外部工具并管理工具批准策略

## 场景标签

`聊天机器人` `语音 Agent` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L5:  All-in-one Model Console WebUI，以 Gemini 原生能力为主，同时支持 OpenAI 兼容标准聊天 API
> L33: **AMC WebUI** 是一款基于 React 19 的 All-in-one Model Console WebUI，主打 Google Gemini 原生能力，并提供额外的 **OpenAI 兼容标准聊天模式**。项目坚持

## 星数曲线

```mermaid
xychart-beta
    title "yeahhe365/AMC-WebUI 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 925 --> 934
    line [933, 932, 931, 932, 931, 928, 927, 928, 927, 926, 927, 927]
```

2026-11-13 933 → 2026-12-12 927（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `6bbd7761d58f` · [字段定义](../../DATASET.md)*
