# yeahhe365/AMC-WebUI

⭐ 927 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/yeahhe365/AMC-WebUI) · [官网](https://all-model-chat.pages.dev/) · 个人维护 · 中文 README

**面向 Gemini 用户的本地优先多模态 AI 聊天 WebUI**

基于 React 19 + Vite 的 All-in-one Model Console WebUI，主打 Gemini 原生能力（Thinking、Live API 实时音视频、Deep Search、代码执行、图片生成、TTS、语音转写），同时提供 OpenAI 兼容聊天模式与 Anthropic/OpenAI Responses 协议连接。本地优先：聊天数据存于浏览器 IndexedDB，支持 PWA 安装；Docker 双服务部署可托管密钥并代理请求。内含 Pyodide 浏览器端 Python 沙箱与 MCP 工具桥接。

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

- Gemini 原生 Live API 双向音视频通话与屏幕共享识别
- 基于 Pyodide (WASM) 的浏览器端 Python 沙箱，按需加载 numpy/pandas 等库
- 支持 MCP 三种传输协议与工具批准机制
- 多 Key 轮换、BYOK 与服务端托管密钥双模式

## 适用场景

- 在浏览器中使用 Gemini 的实时语音通话与图片生成能力
- 自托管部署并统一代理管理多把 Gemini API Key
- 在聊天中对上传的代码库与文件做多模态分析
- 浏览器端直接运行 Python 代码并下载生成文件

## 场景标签

`聊天机器人` `语音 Agent` `图像生成` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L33: **AMC WebUI** 是一款基于 React 19 的 All-in-one Model Console WebUI，主打 Google Gemini 原生能力，并提供额外的 **OpenAI 兼容标准聊天模式**。项目坚持
> L50: - 项目的主能力路径，适用于 Thinking、Live API、Gemini Files API、Deep Search、Google Search、代码执行、图片生成等 Gemini 专属能力
> L97: - **Deep Search**：启用 Google Search 并向模型提供分解问题、多轮搜索和交叉核验的提示词，实际步骤由模型与上游决定

## 星数曲线

```mermaid
xychart-beta
    title "yeahhe365/AMC-WebUI 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 925 --> 933
    line [932, 931, 928, 927, 928, 927, 926, 927, 926, 927, 927]
```

2026-11-20 932 → 2026-12-19 927（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a6235f587bc0` · [字段定义](../../DATASET.md)*
