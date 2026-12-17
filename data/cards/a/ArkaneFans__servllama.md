# ArkaneFans/servllama

⭐ 125 · Dart · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/ArkaneFans/servllama) · 组织维护 · 中文 README

**安卓端统一接入本地与云端 LLM 的聊天应用**

ServLlama 是开源 Android AI 应用：在同一应用内支持离线聊天（llama.cpp 引擎加载 GGUF、MNN 引擎加载 MNN 模型）与自定义 API 云端服务（OpenAI 兼容/Anthropic/Gemini 格式），并可将手机变为 OpenAI 兼容的本地 LLM 服务器供其他客户端调用。附带离线语音工作坊（转录与合成）、内置工具（网页搜索、时间）、Markdown/ZIP 技能包导入及远程 HTTP/SSE MCP 服务器接入。限制：不支持本地 shell 执行与 stdio MCP，同时仅运行一个本地 LLM，工具调用依赖模型能力。通过 GitHub Releases 的 APK 安装，要求 Android 9+ 与 arm64 设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- llama.cpp 与 MNN 双本地推理引擎，支持 GGUF 与 MNN 模型
- 手机可发布为 OpenAI 兼容本地服务器（/v1/models、/v1/chat/completions，含流式）
- Voice Workshop 提供离线语音转文字与文字转语音
- 接入远程 MCP 服务器并管理助手可用工具，工具调用有记录与审批

## 适用场景

- 在手机上离线运行 GGUF/MNN 模型进行对话
- 把手机上的本地模型暴露给局域网内其他 OpenAI 兼容客户端
- 配置自己的 API 服务与本地模型混用聊天
- 离线转录录音并导出 TXT/WAV

## 场景标签

`聊天机器人` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L17: ServLlama is an open-source Android AI app that integrates local models and cloud providers in one place. You can c
> L68: - **Local and cloud models:** support OpenAI-compatible, Anthropic, and Gemini APIs alongside on-device GGUF and MN
> L74: - **Two inference engines:** llama.cpp for GGUF files, and MNN for complete MNN model directories.

## 星数曲线

```mermaid
xychart-beta
    title "ArkaneFans/servllama 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-17"]
    y-axis "stars" 113 --> 126
    line [114, 115, 116, 117, 118, 119, 120, 121, 122, 124, 125, 125]
```

2026-11-18 114 → 2026-12-17 125（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ecd1d3246899` · [字段定义](../../DATASET.md)*
