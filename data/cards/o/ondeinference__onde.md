# ondeinference/onde

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/ondeinference/onde) · [官网](https://ondeinference.com/sdk) · 个人维护

**Apple silicon 端侧推理库：离线运行 LLM 与图像生成**

面向移动与桌面端的端侧推理库，以多 SDK 形式发布：Rust crate 为主，另有 Swift、Kotlin Multiplatform、Flutter、React Native 和 Web SDK。支持加载 GGUF 与 UQFF 格式模型，提供对话、流式输出与 tool calling；Apple 平台走 Metal 后端，其余平台走 CPU，数据不离开设备。Rust 路径另支持图像生成（FLUX.1 Schnell）与基于 Parakeet 的语音转录（需 Xcode 构建并设置部署目标 14.0+）。附带 Onde CLI 用于下载、选模与 GGUF 导出，并配套 Apache-2.0 参考应用 Siti AI。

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

- GGUF/UQFF 模型的端侧对话、流式与 tool calling
- Swift/Kotlin/Flutter/React Native/Web 多端 SDK
- Rust 路径支持 FLUX.1 Schnell 图像生成与 Parakeet 语音转录
- Onde CLI 支持模型下载、选择与 GGUF 导出

## 适用场景

- 在 iOS/macOS/Android 应用中离线集成 LLM 对话
- 对数据隐私有要求、数据不出设备的推理场景
- 构建前用 CLI 试下载与选模，再写应用代码

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L17: Onde runs LLMs and image models on the device: chat, streaming and tool calling over GGUF and
> L19: user data leaving the device. Text works in the Swift, Kotlin, Flutter, React Native and web SDKs;

## 星数曲线

```mermaid
xychart-beta
    title "ondeinference/onde 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-22 31 → 2026-12-21 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6d6304714c35` · [字段定义](../../DATASET.md)*
