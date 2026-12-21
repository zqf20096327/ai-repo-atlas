# Mesutcydev/ios-local-llm

⭐ 31 · Swift · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Mesutcydev/ios-local-llm) · [官网](https://ondevice.fun/local-ai-studio/) · 个人维护

**在 iPhone 上离线运行 LLM 的本地 AI 工作台与本地 API 服务器**

基于 SwiftUI 的 iOS/macCatalyst 应用，在设备端运行语言、视觉、语音与图像生成模型，推理默认本地进行。通过 MLX、llama.cpp、whisper.cpp 与 Core ML 加载模型，提供聊天、代码辅助、摄像头图像分析、语音活动检测/转录/合成及 RAG。可选开启本地 OpenAI/Anthropic/Ollama 兼容 HTTP API，带 bearer 认证与结构化工具调用，并支持配对的 Mac agent 通道。构建需 Apple silicon Mac、Xcode 26、XcodeGen、CocoaPods、CMake，本地编译原生推理框架；仓库不分发模型权重，模型按用户选择从 Hugging Face 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端运行语言/视觉/语音/图像生成模型，默认本地推理
- 可选本地 OpenAI、Anthropic、Ollama 兼容 API 与结构化工具调用
- 从 Hugging Face 发现并下载模型，模型权重不随仓库分发
- 提供 AGENTS.md、llms.txt、组件抽取目录供编码 agent 复用

## 适用场景

- 在 iPhone 无网络环境下本地运行开源 LLM 对话
- 为局域网内的开发工具和 agent 提供本地兼容 API
- 复用仓库中的本地推理组件到自己的 iOS 应用

## 场景标签

`推理引擎` `RAG` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L19: **OnDevice LLM** (this repo) is the main local-first AI workbench
> L21: image-generation models on the device, and exposes opt-in OpenAI-, Anthropic-,
> L145: git clone --recurse-submodules https://github.com/Mesutcydev/ios-local-llm.git

## 星数曲线

```mermaid
xychart-beta
    title "Mesutcydev/ios-local-llm 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-14", "2026-12-20", "2026-12-21"]
    y-axis "stars" 21 --> 32
    line [22, 23, 24, 25, 26, 27, 29, 31, 31]
```

2026-11-22 22 → 2026-12-21 31（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `14063483e6ac` · [字段定义](../../DATASET.md)*
