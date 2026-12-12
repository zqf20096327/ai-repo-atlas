# ondeinference/onde

⭐ 31 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/ondeinference/onde) · [官网](https://ondeinference.com/sdk) · 个人维护

**在 Apple silicon 等设备端运行 LLM 与图像模型的推理引擎**

一个本地推理引擎：在设备端加载 GGUF 与 UQFF（mistral.rs 预量化）格式模型，支持对话、流式输出与工具调用，通过 Rust feature 开启 FLUX.1 Schnell 图像生成；Apple 平台走 Metal，其他平台用 CPU，数据不离开设备。面向在 App 中嵌入端侧 AI 的移动与桌面开发者，提供 Swift、Kotlin Multiplatform、Flutter、React Native 与 Web SDK，并附 CLI 用于模型下载测试，及开源参考应用 Siti AI。图像生成仅 Rust 支持，且需桌面级内存。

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

- 支持 GGUF 与 UQFF 模型格式及原位量化（ISQ）
- Swift/Kotlin/Flutter/React Native/Web 多端 SDK（文本）
- feature "diffusion" 开启 FLUX.1 Schnell 图像生成（仅 Rust）
- MIT 与 Apache 2.0 双许可，基于 mistral.rs 引擎

## 适用场景

- 在 iOS/Android 应用中嵌入完全离线的本地聊天能力
- 为移动应用构建不经过服务器的 on-device agent
- 在 Mac 桌面端本地生成 FLUX.1 Schnell 图像

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5:  Run LLMs and image models on-device with Onde Inference, with first-class support for Apple silicon.
> L21: |**Text**|Chat, streaming, tool calling. GGUF and UQFF models, plus in-situ quantization (ISQ).|
> L26: Onde runs the models. Ed, the agent layer above it, turns them into an agent your app can embed.

## 星数曲线

```mermaid
xychart-beta
    title "ondeinference/onde 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-13 31 → 2026-12-12 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `95f19b94335c` · [字段定义](../../DATASET.md)*
