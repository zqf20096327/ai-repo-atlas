# yeahhe365/AMC-WebUI

⭐ 927 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/yeahhe365/AMC-WebUI) · [官网](https://all-model-chat.pages.dev/) · 个人维护 · 中文 README

**面向 Gemini 用户的本地优先多模态 AI 聊天 WebUI**

基于 React 18 + Vite 的 Web 控制台，主打 Gemini 原生能力：深度推理可视化、Live API 实时音视频、语音合成与转录、图片生成、浏览器端 Python 沙箱（Pyodide）、深度搜索、MCP 工具桥接与多 Key 轮询管理。同时提供 OpenAI 兼容聊天模式（独立 Key/Base URL/模型列表，不走 Gemini 工具链）。聊天数据默认存浏览器 IndexedDB；支持本地开发、Docker 双容器部署与静态前端加独立 Node API 三种形态。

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

- Gemini 原生能力：Thinking、Live API、深度搜索、TTS/转录、图片生成
- 浏览器端 Pyodide Python 沙箱，按需加载 numpy/pandas 等科学包
- MCP 支持（stdio/SSE/Streamable HTTP）与工具调用默认弹窗授权
- 多 Key 轮询、七种界面语言、PWA 可安装与离线 Shell

## 适用场景

- 在浏览器中与 Gemini 进行多模态聊天与实时语音通话
- 自托管部署一个 BYOK 的 Gemini 前端并代理请求
- 通过 MCP 接入自定义工具并管理提示词与资源
- 用浏览器 Python 沙箱执行数据分析并下载结果

## 场景标签

`聊天机器人` `语音 Agent` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L33: **AMC WebUI** 是一款基于 React 18 的 All-in-one Model Console WebUI，主打 Google Gemini 原生能力，并提供额外的 **OpenAI 兼容标准聊天模式**。项目坚持
> L49: - 项目的主能力路径，适用于 Thinking、Live API、Gemini Files API、Deep Search、Google Search、代码执行、图片生成等 Gemini 专属能力

## 星数曲线

```mermaid
xychart-beta
    title "yeahhe365/AMC-WebUI 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 926 --> 934
    line [932, 929, 930, 933, 932, 931, 932, 931, 928, 927, 928, 927, 927]
```

2026-11-07 932 → 2026-12-07 927（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2e3591542011` · [字段定义](../../DATASET.md)*
