# RunanywhereAI/runanywhere-sdks

⭐ 10,363 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/RunanywhereAI/runanywhere-sdks) · [官网](https://www.runanywhere.ai) · 组织维护

**在手机/桌面/浏览器本地运行 LLM、语音、视觉的多平台 SDK**

围绕单一 C++ 核心的 8 个 SDK（Swift/Kotlin/Flutter/React Native/Web/Electron/Python/CLI），通过能力注册表将调用路由到设备上最合适的推理引擎（QHexRT、MLX、llama.cpp、sherpa+ONNX、Core ML），覆盖文本生成、结构化输出、工具调用、视觉问答、语音转写、语音合成、语音代理管线、嵌入、RAG 与图像生成。全部能力默认在本机执行、可离线运行；另提供 macOS 上的局域网模型托管供 iOS/Android 客户端发现与流式调用。Python 包暂未发布 PyPI，需按 README 从源码构建。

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

- 8 个 SDK 共享一个 C++ 核心与同一语义 API，按平台提供包管理器安装或源码构建
- 能力注册表自动路由到 Hexagon NPU / Apple Neural Engine / Metal / CUDA / WebGPU / CPU
- 覆盖 LLM、VLM、STT、TTS、VAD、语音管线、嵌入、RAG、扩散图像生成
- wally CLI 支持 `wally serve` 起本机 OpenAI 兼容 API 与模型拉取

## 适用场景

- 在移动端 App 内离线运行本地 LLM 对话与语音代理
- 在浏览器中用 WASM+WebGPU 跑模型推理
- 把 macOS 加载的模型通过局域网共享给 iOS/Android 设备使用

## 场景标签

`推理引擎` `语音识别` `语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L14:  RunAnywhere architecture: eight SDKs over one C++ core, a capability registry that routes to QHexRT, MLX, llama.cp
> L16:  Eight SDKs, one C++ core. A capability registry routes every call to the best engine on the device,
> L238: |SDK|Platforms|Status|Install|Docs|

## 星数曲线

```mermaid
xychart-beta
    title "RunanywhereAI/runanywhere-sdks 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10354 --> 10364
    line [10362, 10363, 10361, 10358, 10359, 10358, 10359, 10357, 10355, 10357, 10358, 10357, 10356, 10355, 10357, 10356, 10359, 10362, 10361, 10363]
```

2026-12-03 10,362 → 2027-01-01 10,363（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `3e003606d0b6` · [字段定义](../../DATASET.md)*
