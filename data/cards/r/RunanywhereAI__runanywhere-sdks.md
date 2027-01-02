# RunanywhereAI/runanywhere-sdks

⭐ 10,363 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/RunanywhereAI/runanywhere-sdks) · [官网](https://www.runanywhere.ai) · 组织维护

**端侧本地运行 AI 的多平台 SDK 套件**

八个 SDK 共享一个 C++ 核心，面向手机、浏览器、桌面与服务器提供完全本地运行的 LLM、视觉语言模型、语音识别/合成、语音代理、嵌入、RAG 与图像生成能力。核心机制是能力注册表按设备自动路由到 QHexRT、MLX、llama.cpp、sherpa+ONNX、Core ML 等引擎，配合 Console 部署模型并收集遥测。各 SDK 状态不一：Swift/Kotlin/wally 为 Stable，Python 为 Alpha 且需从源码构建，Electron 为 Windows x64 Preview。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 八个 SDK 覆盖 Swift/Kotlin/Flutter/RN/Web/Electron/Python/CLI，同一语义 API
- 能力注册表按设备路由引擎（Hexagon NPU、ANE、Metal、CUDA、WebGPU、CPU）
- LLM/VLM/STT/TTS/嵌入/RAG/结构化输出/工具调用/图像生成均在本设备运行
- Connect 支持受信任局域网内 macOS 主机向 iOS/iPadOS/Android 客户端共享模型

## 适用场景

- 在移动 App 中离线运行 LLM 对话与语音助手
- 浏览器内通过 WASM+WebGPU 运行本地推理
- 跨平台应用用同一 API 接入本地 AI 能力

## 场景标签

`语音 Agent` `语音合成` `语音识别` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L14:  RunAnywhere architecture: eight SDKs over one C++ core, a capability registry that routes to QHexRT, MLX, llama.cp
> L16:  Eight SDKs, one C++ core. A capability registry routes every call to the best engine on the device,
> L21: Every capability below runs fully on-device behind one semantic API across the eight SDKs.

## 星数曲线

```mermaid
xychart-beta
    title "RunanywhereAI/runanywhere-sdks 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10354 --> 10364
    line [10363, 10361, 10358, 10359, 10358, 10359, 10357, 10355, 10357, 10358, 10357, 10356, 10355, 10357, 10356, 10359, 10362, 10361, 10363, 10363]
```

2026-12-04 10,363 → 2027-01-02 10,363（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `01332aee557b` · [字段定义](../../DATASET.md)*
