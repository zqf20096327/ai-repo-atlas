# jan3dev/a1echos

⭐ 16 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/jan3dev/a1echos) · [官网](https://www.a1lab.com/echos) · 组织维护

**移动端本地语音转录应用，录音转文字不出设备**

基于 Expo / React Native 的移动端应用，提供实时流式与文件两种语音转录方式，推理通过 sherpa-onnx 在设备本地运行。会话与转录文本本地存储，音频以 AES-GCM 加密落盘，支持主题、语言、ASR 模型选择、隐身模式等设置。内置 Whisper Base 模型，其余模型（Whisper Small、NeMo Parakeet V3、Qwen3 ASR）按需从 HuggingFace 下载。因使用原生模块，需开发构建，不支持 Expo Go。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时流式与文件转录，经 sherpa-onnx 全程设备端运行
- 内置 Whisper Base，可按需下载 Small / NeMo Parakeet V3 / Qwen3 ASR
- 会话与转录本地存储，音频 AES-GCM 加密
- 隐身模式与每模型语言设置

## 适用场景

- 手机上离线录音并转成文字笔记
- 在设备本地处理语音而不上传音频
- 在多种 ASR 模型间切换以覆盖不同语言

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L6: On-device voice notes + transcription built with Expo / React Native.
> L10: - **Record + transcribe**: real-time streaming and file-based transcription via sherpa-onnx
> L45: Transcription runs on-device via sherpa-onnx. Only Whisper Base is bundled; the rest are downloaded on demand from 

## 星数曲线

```mermaid
xychart-beta
    title "jan3dev/a1echos 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-30"]
    y-axis "stars" 12 --> 17
    line [13, 15, 16, 16]
```

2026-12-01 13 → 2026-12-30 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4c663812fadc` · [字段定义](../../DATASET.md)*
