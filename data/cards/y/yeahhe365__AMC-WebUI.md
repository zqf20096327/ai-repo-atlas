# yeahhe365/AMC-WebUI

⭐ 926 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/yeahhe365/AMC-WebUI) · [官网](https://all-model-chat.pages.dev/) · 个人维护 · 中文 README

**面向 Gemini 用户的本地优先多模型聊天工作台 WebUI**

基于 React 19 + Vite 的 Web 前端，主打 Gemini 原生能力（Thinking、Live API 实时音视频、Deep Search、代码执行沙箱、图片生成、语音转写/TTS），并另设 OpenAI 兼容聊天模式（独立 Key/Base URL/模型列表）。Local-First：聊天数据存于浏览器 IndexedDB；可选 Docker web+api 双容器部署，由服务端代理请求与托管密钥。支持 MCP 工具桥接（stdio/SSE/Streamable HTTP）、多 Key 轮换、七种界面语言与 PWA 安装。安全边界说明指出默认 BYOK 方案定位于受信任自托管环境，公网开放需自行补充鉴权与防护。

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

- Gemini 原生能力：Thinking、Live API、Files API、Deep Search、图片生成、TTS 与实时转写
- 浏览器端 Python 沙箱（Pyodide WASM），自动检测并按需加载 numpy/pandas/scipy 等依赖
- MCP 支持：三种传输协议、工具/提示词/资源管理与批准机制
- 双 API 模式与多 Key 轮换，Gemini 与 OpenAI 兼容配置相互隔离

## 适用场景

- 本地自托管一个 Gemini 多模态聊天与文件处理工作台
- 通过 Live API 与模型进行实时语音通话和屏幕共享视觉识别
- 在浏览器里用 Python 沙箱跑数据分析并生成图表
- 接多个第三方 OpenAI 兼容服务商做统一聊天界面与用量记录

## 场景标签

`聊天机器人` `语音 Agent` `图像生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5:  All-in-one Model Console WebUI，以 Gemini 原生能力为主，同时支持 OpenAI 兼容标准聊天 API
> L33: **AMC WebUI** 是一款基于 React 19 的 All-in-one Model Console WebUI，主打 Google Gemini 原生能力，并提供额外的 **OpenAI 兼容标准聊天模式**。项目坚持

## 星数曲线

```mermaid
xychart-beta
    title "yeahhe365/AMC-WebUI 星数(近 11 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14"]
    y-axis "stars" 925 --> 933
    line [932, 931, 932, 931, 928, 927, 928, 927, 926, 927, 926]
```

2026-11-15 932 → 2026-12-14 926（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 low · 依据 README sha `77b54fc09ef3` · [字段定义](../../DATASET.md)*
