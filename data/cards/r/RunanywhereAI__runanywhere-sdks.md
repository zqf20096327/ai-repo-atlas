# RunanywhereAI/runanywhere-sdks

⭐ 10,362 · C++ · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/RunanywhereAI/runanywhere-sdks) · [官网](https://www.runanywhere.ai) · 组织维护

**跨八个平台 SDK 在手机/桌面/浏览器本地运行 LLM、语音与图像生成**

围绕单一 C++ 核心的八个 SDK（Swift/Kotlin/Flutter/RN/Web/Electron/Python/wally），通过能力注册表将调用路由到设备上适配的推理引擎（QHexRT、MLX、llama.cpp、sherpa+ONNX、Core ML），覆盖 LLM 流式生成、结构化输出、工具调用、VLM、STT/TTS、语音 agent 管线、嵌入、RAG 与扩散图像生成。模型默认完全在端侧运行，支持离线；附 Connect 功能允许 macOS 宿主在可信局域网内向 iOS/iPadOS/Android 客户端共享已加载模型。部分平台处于 Beta/Preview/Alpha 阶段，Python 尚无预编译 wheel。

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

- 八个 SDK 共享同一 C++ 核心与 0.20.x 版本线，API 语义一致
- 能力注册表按设备自动路由引擎：Hexagon NPU、Apple 神经引擎、Metal、CUDA、WebGPU、CPU
- 覆盖 LLM/VLM/STT/TTS/VAD/RAG/嵌入/图像生成等 20+ 能力矩阵
- wally CLI 提供 OpenAI 兼容本地服务（wally serve）与模型下载

## 适用场景

- 在 Android/iOS 应用内离线运行本地大模型对话与语音助手
- 为跨平台应用接入统一的端侧推理 API
- 在浏览器中通过 WASM+WebGPU 运行 LLM 与语音能力
- 局域网内多设备共享宿主机已加载的模型

## 场景标签

`语音 Agent` `语音合成` `图像生成` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L14:  RunAnywhere architecture: eight SDKs over one C++ core, a capability registry that routes to QHexRT, MLX, llama.cp
> L21: Every capability below runs fully on-device behind one semantic API across the eight SDKs.

## 星数曲线

```mermaid
xychart-beta
    title "RunanywhereAI/runanywhere-sdks 星数(近 21 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 10354 --> 10364
    line [10357, 10359, 10362, 10363, 10361, 10358, 10359, 10358, 10359, 10357, 10355, 10357, 10358, 10357, 10356, 10355, 10357, 10356, 10359, 10362, 10362]
```

2026-11-29 10,357 → 2026-12-28 10,362（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d291517fb083` · [字段定义](../../DATASET.md)*
