# zhu-j-faceonlive/Chotu-TTS

⭐ 410 · JavaScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/zhu-j-faceonlive/Chotu-TTS) · [官网](https://huggingface.co/spaces/Zhu-FaceOnLive/Chotu-TTS) · 组织维护

**面向 LLM 语音代理的 1MB 流式离线英文 TTS 模型**

一个 0.99 MB 的量化 ONNX 神经语音合成模型，含内置声码器，在单 CPU 核上以约 100 倍实时速度生成 24 kHz 音频，支持逐词输入的流式推理（约 8 个音素前瞻）。提供 Python 单文件封装与 CLI、FastAPI 的 OpenAI 兼容 /v1/audio/speech 端点示例、浏览器 WebAssembly 方案及原始 ONNX 张量契约文档，覆盖 C++/Rust/Swift/Kotlin/Go 接入。内置 8 个美英音色，可按权重混合生成新音色；不支持语音克隆与语速/音高控制，仅支持英文。Apache-2.0 许可，浏览器 worker 打包的 espeak-ng 为 GPL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整个模型含声码器为单个 0.99 MB ONNX 文件，单 CPU 核约 100 倍实时
- 音素级双向流式：首块音频在首词到达数毫秒后输出
- 提供 OpenAI 兼容语音端点示例，兼容 OpenAI/Ollama/vLLM/llama.cpp 输出接入
- 8 个可加权混合的内置音色，全离线运行无需 GPU 与 API key

## 适用场景

- 让 LLM 语音代理在模型还在生成文本时就开始朗读回答
- 在浏览器网页中做完全离线的端侧语音合成
- 为嵌入式和边缘设备固件集成小型 TTS
- 自建 OpenAI SDK 可直接调用的语音合成服务端点

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L19: **Chotu-TTS** is a tiny neural text-to-speech (TTS) model for English. The whole model, vocoder included, is a sing
> L67: |**LLM voice agent**|Speak an LLM's answer while the LLM is still writing it (OpenAI, Ollama, vLLM, llama.cpp)|5 mi

## 星数曲线

```mermaid
xychart-beta
    title "zhu-j-faceonlive/Chotu-TTS 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13 --> 446
    line [49, 178, 286, 410]
```

2026-12-21 49 → 2026-12-24 410（+361）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `42fd4d8e9e9b` · [字段定义](../../DATASET.md)*
