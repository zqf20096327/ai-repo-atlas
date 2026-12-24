# ondeinference/onde

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ondeinference/onde) · [官网](https://ondeinference.com/sdk) · 个人维护

**给移动/桌面开发者在端侧运行 LLM 与图像模型的推理库**

Rust 编写的端侧推理库，通过 GGUF 与 UQFF 格式运行 LLM（聊天、流式输出、tool calling）与图像模型，Apple 平台走 Metal，其他平台走 CPU，全部在设备本地执行、无需云端调用。面向在其应用中集成端侧 AI 的开发者，提供 Swift、Kotlin Multiplatform、Flutter、React Native 与 Web 多语言 SDK，另有 Onde CLI 用于模型下载、选择与 GGUF 导出。Apple Silicon 上可通过 speech feature 调用 Parakeet 模型做语音转写。加载的模型各自有独立许可，使用者需自行遵守。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GGUF/UQFF 模型的端侧推理：聊天、流式输出、tool calling，无云依赖
- Swift/Kotlin/Flutter/React Native/Web 五种 SDK + Rust crate
- Apple 平台 Metal 加速，其余平台 CPU 运行
- Apple Silicon 上支持 Parakeet TDT 0.6B v3 语音转写（speech feature）

## 适用场景

- 在 iOS/macOS 应用中离线运行 Qwen 等 LLM 做聊天与工具调用
- 为跨平台移动 App 集成不外传用户数据的端侧推理能力
- 在 Apple Silicon Mac 上做本地语音转写
- 用 Onde CLI 先下载/选择模型再写应用代码

## 场景标签

`推理引擎` `图像生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5:  Run LLMs and image models on-device with Onde Inference, with first-class support for Apple silicon.
> L17: Onde runs LLMs and image models on the device: chat, streaming and tool calling over GGUF and

## 星数曲线

```mermaid
xychart-beta
    title "ondeinference/onde 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-25 31 → 2026-12-24 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f94ce88c514f` · [字段定义](../../DATASET.md)*
