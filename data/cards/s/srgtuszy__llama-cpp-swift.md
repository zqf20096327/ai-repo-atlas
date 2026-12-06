# srgtuszy/llama-cpp-swift

⭐ 70 · Swift · MIT · 推送 2026-11-29 · [GitHub](https://github.com/srgtuszy/llama-cpp-swift) · 个人维护

**在 Apple/Linux 设备上本地运行 LLM 的 Swift 绑定库**

为 llama.cpp 提供 Swift 语言绑定，使开发者能在设备上直接运行兼容的 LLM 模型。通过 Swift Package Manager 安装，支持基于结构化并发（async/await）的流式输出，声明兼容 Swift 6。macOS 与 Linux 平台可用。README 附带初始化模型与推理调用的用法示例，并在 example/ 目录提供示例应用；单元测试与从 URL/HuggingFace 下载模型功能在 TODO 中尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 llama.cpp 的 Swift 绑定，本地运行 LLM
- 通过结构化并发支持流式输出
- Swift 6 兼容，macOS 与 Linux 支持
- 提供 example/ 示例应用

## 适用场景

- 在 macOS/Linux 应用中集成本地 LLM 推理
- 用 Swift 开发端侧大模型功能
- 以流式方式输出模型生成文本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Swift bindings for llama.cpp thanks to which you'll be able to run compatible LLM models directly on your device.
> L9: - Supports streaming via structured concurrency

## 星数曲线

```mermaid
xychart-beta
    title "srgtuszy/llama-cpp-swift 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-06"]
    y-axis "stars" 69 --> 71
    line [70, 70]
```

2026-11-30 70 → 2026-12-06 70（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `cf0a1dfbce5a` · [字段定义](../../DATASET.md)*
