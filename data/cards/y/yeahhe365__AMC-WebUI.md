# yeahhe365/AMC-WebUI

⭐ 928 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yeahhe365/AMC-WebUI) · [官网](https://all-model-chat.pages.dev/) · 个人维护 · 中文 README

**面向 Gemini 用户的本地优先多模态聊天 WebUI**

基于 Vite + React 19 的单页应用，主打 Gemini 原生能力（Thinking、Live API 音视频实时交互、Deep Search、Files API、图片生成、TTS/转写），同时提供 OpenAI 兼容聊天模式及 Anthropic/Responses 协议连接第三方服务。本地优先：聊天数据存于浏览器 IndexedDB，内置 Pyodide 浏览器端 Python 沙箱与 MCP 工具桥接；支持静态部署、Docker Compose 双容器部署与服务端托管密钥。OpenAI 兼容模式不覆盖 Gemini 原生工具链，公开开放部署需自行补充鉴权。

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

- Gemini 原生能力：Live API 语音通话、屏幕共享视觉识别、图片生成、TTS/转写
- OpenAI 兼容模式可接入任意 chat/completions 服务，密钥与模型列表独立配置
- 浏览器端 Pyodide (WASM) Python 沙箱，按需自动加载 numpy/pandas 等依赖
- 支持 MCP（stdio/SSE/Streamable HTTP）、多 Key 轮换与本地日志价格统计

## 适用场景

- 在浏览器中集中使用 Gemini 多模态与实时音视频对话
- 通过一个界面管理多个 OpenAI 兼容第三方服务商与多把 API Key
- 自托管部署（Docker/NAS）并让服务端代理 Gemini 请求
- 在聊天中进行浏览器端 Python 代码执行与文件分析

## 场景标签

`聊天机器人` `图像生成` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L5:  All-in-one Model Console WebUI，以 Gemini 原生能力为主，同时支持 OpenAI 兼容标准聊天 API
> L33: **AMC WebUI** 是一款基于 React 19 的 All-in-one Model Console WebUI，主打 Google Gemini 原生能力，并提供额外的 **OpenAI 兼容标准聊天模式**。项目坚持

## 星数曲线

```mermaid
xychart-beta
    title "yeahhe365/AMC-WebUI 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 925 --> 933
    line [932, 931, 928, 927, 928, 927, 926, 927, 926, 927, 928, 928]
```

2026-11-24 932 → 2026-12-23 928（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `48ec427ced4c` · [字段定义](../../DATASET.md)*
