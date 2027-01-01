# ondeinference/onde

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ondeinference/onde) · [官网](https://ondeinference.com/sdk) · 个人维护

**为开发者提供的在 Apple silicon 等设备本地运行 LLM 与图像模型的推理 SDK**

Onde Inference 提供 Rust crate 及 Swift、Kotlin、Flutter、React Native、Web 多平台 SDK，在设备本地运行 GGUF 与 UQFF 格式的 LLM：支持对话、流式输出与工具调用，Apple 平台走 Metal 后端，其余平台走 CPU。图像生成（FLUX.1 Schnell）目前仅 Rust 可用；Apple Silicon 上可开启 speech 特性进行语音转录（需 Xcode 构建，首次加载约 460 MB）。SDK 默认上报匿名使用统计，可通过环境变量或 API 关闭。另提供 CLI 与基于该库的参考应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Swift/Kotlin/Flutter/React Native/Web 多语言 SDK 加 Rust crate
- GGUF 与 UQFF 模型格式，支持聊天、流式与工具调用
- Apple 平台 Metal 后端，其余平台 CPU 运行
- Apple Silicon 上基于 Parakeet 的语音转录（speech 特性）

## 适用场景

- 在移动或桌面应用中集成本地 LLM 对话且不依赖云端
- 使用 Rust 在 Apple silicon 设备上生成图像
- 在 macOS 应用中加入离线语音转文字功能

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L17: Onde runs LLMs and image models on the device: chat, streaming and tool calling over GGUF and
> L19: user data leaving the device. Text works in the Swift, Kotlin, Flutter, React Native and web SDKs;
> L23: selection or GGUF export before writing app code, use Onde CLI.

## 星数曲线

```mermaid
xychart-beta
    title "ondeinference/onde 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-03 31 → 2027-01-01 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b48fdd5e98c3` · [字段定义](../../DATASET.md)*
