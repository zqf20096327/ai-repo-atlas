# john-rocky/EdgeLLM

⭐ 37 · Swift · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/john-rocky/EdgeLLM) · [官网](https://john-rocky.github.io/) · 个人维护

**让 iOS 开发者一行代码在设备本地运行 LLM 的 Swift 库**

面向 iOS/macOS/visionOS 开发者的 Swift 包，将 MLC-LLM 编译后的模型接入 Swift API：一行调用即可完成对话，支持流式逐 token 输出、系统提示词、多轮对话、生成参数配置与 SwiftUI 绑定。模型（Qwen 0.6B / Gemma 2B / Phi-3.5 Mini）首次使用时自动下载并缓存，全部在设备本地运行；支持接入自带的 MLC-compiled 自定义模型。要求 iOS 14+、Xcode 15+、4GB 以上存储空间，推荐 iPhone 12 及更新设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行 Swift 代码调用本地 LLM 对话
- Metal GPU 加速的设备端推理，全程本地运行
- 流式输出、系统提示词、多轮对话与 SwiftUI Observable 封装
- 模型下载/缓存/磁盘清理管理，支持自带 MLC-compiled 模型

## 适用场景

- 在 iOS App 中加入本地离线聊天功能
- 按设备性能选择不同大小的模型（低端机用 0.6B）
- 用 SwiftUI 快速搭建带性能指标的流式聊天演示

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12:  Run Large Language Models on iOS devices with just one line of code
> L230: EdgeLLM is built on top of the MLC-LLM project.

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/EdgeLLM 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-27 36 → 2026-12-26 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5d70eb2d85ce` · [字段定义](../../DATASET.md)*
