# abdelrazzakkayrawan/voxlocal

⭐ 8 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/abdelrazzakkayrawan/voxlocal) · 个人维护 · 中文 README

**面向本地 LLM 的全双工本地语音引擎，解决外放回声与打断延迟**

用 Rust 实现的本地语音助手音频层：通过纯 Rust WebRTC AEC3、高通滤波、噪声抑制与 AGC2 消除外放回声，配合 Silero VAD v5 实现约 80–100ms 的声学打断截断；STT 依赖 Python 的 faster-whisper（CUDA/CPU），TTS 默认 Piper（含阿拉伯语选项）。支持 Ollama 原生 /api/chat 与任意 OpenAI 兼容服务器（LM Studio、llama.cpp、vLLM 等）。Windows 提供 GitHub Releases 预构建包，也可 cargo 从源码构建；主要在 Windows 11 + NVIDIA CUDA 上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Rust WebRTC AEC3（sonora）+ Silero VAD v5，外放场景 0 误打断
- 约 80–100ms barge-in、中位约 650ms 后 VAD 管线延迟（README 基准数据）
- 支持 Ollama 原生 API 与自动探测的 OpenAI 兼容 SSE 端点
- 为 Freefall 桌面语音代理提供全双工语音桥（含安全 dry-run 模式）

## 适用场景

- 在笔记本外放（不用耳机）下与本地 Ollama 语音对话
- 需要随时打断 AI 说话的实时语音交互场景
- 给 Freefall 语音控制代理加可持续监听与语音打断能力

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **Native Rust full-duplex local voice engine for Ollama, LM Studio, llama.cpp, vLLM & Freefall — WebRTC AEC3, ~80–10
> L15: `voxlocal` solves the hard real-time audio layer in native Rust:
> L19: - **Works with any local LLM server:** Native Ollama `/api/chat` (`think: false` for Qwen3/DeepSeek) **plus** auto-

## 星数曲线

```mermaid
xychart-beta
    title "abdelrazzakkayrawan/voxlocal 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-26 7 → 2026-12-31 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `451018cf6913` · [字段定义](../../DATASET.md)*
