# waifuai/waifu-companion

⭐ 43 · JavaScript · MIT-0 · 推送 2026-11-19 · [GitHub](https://github.com/waifuai/waifu-companion) · [官网](https://waifuai.com) · 个人维护

**浏览器端 Live2D AI 伴侣：语音对话、长期记忆、可自定义人格**

纯客户端 Web 应用，通过本地静态服务器运行，加载 Live2D Cubism 角色模型（50+ 内置模型，支持自定义 model3.json）。LLM 侧支持 Groq 与 OpenRouter，带流式输出、模型故障自动回退及离线本地启发式引擎。语音链路含 Kokoro 本地 ONNX TTS、TikTok TTS、浏览器 SpeechSynthesis 回退与 Web Speech API 语音输入。记忆机制支持跨会话保存事实、自动摘要与可配置记忆深度，可在设置中关闭或清除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Groq 与 OpenRouter 双 provider 接入，含流式输出与优先级回退
- Kokoro 本地 ONNX TTS（WebGPU/WASM）与 Web Speech API 语音输入
- Live2D 模型画廊、多角色同屏与情绪驱动表情动作
- 跨会话长期记忆、自动摘要与可编辑/清除的保存事实

## 适用场景

- 在浏览器里与 Live2D 角色进行语音对话
- 自定义角色人格与背景作为桌面陪伴
- 离线环境下用本地回退引擎测试交互

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: **Waifu Companion** is a fully customizable, browser-based intelligent assistant that brings your favorite character
> L116: |Provider|Setup|Streaming|Free Models|
> L29: - **Contextual Memory**: The AI remembers previous interactions with configurable memory depth. Remember me between

## 星数曲线

```mermaid
xychart-beta
    title "waifuai/waifu-companion 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-06"]
    y-axis "stars" 37 --> 44
    line [38, 39, 40, 41, 42, 43, 43]
```

2026-11-06 38 → 2026-12-06 43（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `91fd6f066825` · [字段定义](../../DATASET.md)*
