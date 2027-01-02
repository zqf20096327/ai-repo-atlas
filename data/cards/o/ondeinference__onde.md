# ondeinference/onde

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ondeinference/onde) · [官网](https://ondeinference.com/sdk) · 个人维护

**面向开发者的 Apple silicon 端上 LLM/图像推理 SDK**

Onde 是一个让 LLM 与图像模型在设备端运行的推理库，对 Apple silicon 提供首选支持：基于 GGUF 与 UQFF 格式模型，Apple 平台走 Metal、其余平台走 CPU，无云端调用与数据上传。通过 Rust crate（cargo add）与 Swift、Kotlin Multiplatform、Flutter、React Native、Web 多端 SDK 分发；支持聊天、流式输出与工具调用，图像生成（FLUX.1 Schnell）目前仅限 Rust；macOS 上另可经 speech feature 用 Parakeet 转录语音。构建需 Xcode，macOS 部署目标需 14.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GGUF/UQFF 模型的端上聊天、流式与工具调用（Metal/CPU）
- Swift、Kotlin、Flutter、React Native、Web 多语言 SDK
- speech feature 下用 Parakeet TDT 0.6B v3 做语音转录
- 内置匿名遥测 Onde Pulse，可经 ONDE_DISABLE_PULSE=1 关闭

## 适用场景

- 在 iOS/macOS 应用中离线运行本地 LLM 对话
- 给移动端应用加端上推理而无需云 API
- 在 Apple silicon Mac 上做本地语音转录

## 场景标签

`推理引擎` `图像生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L17: Onde runs LLMs and image models on the device: chat, streaming and tool calling over GGUF and
> L22: Ed is the agent layer on top. To try downloads, model
> L28: cargo add onde

## 星数曲线

```mermaid
xychart-beta
    title "ondeinference/onde 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-04 31 → 2027-01-02 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2cb127033b79` · [字段定义](../../DATASET.md)*
