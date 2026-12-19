# ondeinference/onde

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ondeinference/onde) · [官网](https://ondeinference.com/sdk) · 个人维护

**在 Apple silicon 等设备本地运行 LLM 与图像模型的多端推理库**

Onde 是以 Rust crate 为核心的端侧推理库，支持 GGUF 与 UQFF 模型的对话、流式输出与 tool calling，Apple 平台经 Metal 加速，其他平台走 CPU；数据不出设备、无云端按次调用成本。文本推理通过 Swift、Kotlin Multiplatform、Flutter、React Native 与 Web SDK 提供；图像生成（FLUX.1 Schnell）目前仅 Rust 路径。另提供 Onde CLI 做模型下载、选择与 GGUF 导出，及基于 Tauri 的参考应用 Siti AI。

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

- GGUF/UQFF 模型的端侧推理：chat、流式输出与 tool calling
- Swift/Kotlin/Flutter/React Native/Web 多 SDK，Apple 平台用 Metal，其余用 CPU
- GgufModelConfig::platform_default() 按设备自动选择适配模型
- 图像生成支持 FLUX.1 Schnell（仅 Rust，需桌面级内存）

## 适用场景

- 在 iOS/macOS 应用中离线运行 LLM 对话与工具调用
- 用 Flutter 或 React Native 给移动应用加本地推理能力
- 内网或隐私敏感场景下不依赖云 API 的文本生成

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5:  Run LLMs and image models on-device with Onde Inference, with first-class support for Apple silicon.
> L17: Onde runs LLMs and image models on the device: chat, streaming and tool calling over GGUF and
> L28: cargo add onde

## 星数曲线

```mermaid
xychart-beta
    title "ondeinference/onde 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-20 31 → 2026-12-19 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `41400bc77643` · [字段定义](../../DATASET.md)*
