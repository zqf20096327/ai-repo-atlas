# iBz-04/quaynor

⭐ 35 · Rust · GPL-3.0 · 推送 2026-11-06 · [GitHub](https://github.com/iBz-04/quaynor) · [官网](https://www.quaynor.site) · 个人维护

**给移动/跨端开发者的 Rust 本地 LLM 推理引擎与多语言绑定**

用 Rust 编写的本地 LLM 推理引擎：加载 GGUF 模型，在设备端或 GPU（Vulkan/Metal 后端）上运行，数据不上云。核心能力包括流式对话、Minijinja 聊天模板、tokenizer 辅助、可选嵌入与 cross-encoder 重排、GBNF 语法约束工具调用。以 Cargo workspace 提供 Rust 核心，另通过 crates.io/pub.dev/npm/PyPI/SwiftPM/Gradle 分发 Python、Flutter、React Native、Swift、Kotlin 绑定，各绑定保持一致的 Chat/ask API。桌面（Windows/Linux/macOS）与 Android/iOS 均有对应绑定覆盖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 核心，加载 GGUF 模型，Vulkan/Metal GPU 后端
- 五种语言绑定（Python/Flutter/RN/Swift/Kotlin）共享统一 Chat/ask API
- GBNF 语法约束工具调用与嵌入/cross-encoder 重排
- 离线推理，模型可从本地或 Hugging Face 路径加载

## 适用场景

- 在移动应用中嵌入离线本地 LLM 对话
- 同一套推理代码跨 iOS/Android/桌面复用
- 在端侧实现语法约束的工具调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Embed **local LLMs** in your app: load GGUF checkpoints, chat on-device or on the GPU, and keep data off the cloud. 
> L13: - **Runtime:** Rust core that loads **GGUF** models and using **Vulkan** or **Metal** where the platform enables GP
> L20: - **One chat-style API across bindings** - `Chat`/`ask` patterns align so you can move ideas between Python, Flutte

## 星数曲线

```mermaid
xychart-beta
    title "iBz-04/quaynor 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-22", "2026-12-09"]
    y-axis "stars" 34 --> 37
    line [36, 35, 35]
```

2026-11-10 36 → 2026-12-09 35（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `815c1f12e61a` · [字段定义](../../DATASET.md)*
