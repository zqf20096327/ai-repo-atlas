# leonickson1/Swiftlet

⭐ 700 · Swift · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/leonickson1/Swiftlet) · [官网](https://monishsoundarraj.com) · 个人维护

**在 Apple 设备本地流式运行大容量 Qwen MoE 模型的运行时**

Swift+Metal 编写的推理运行时，面向 Qwen3-Next/Qwen3.5/3.6/Qwen4 MoE 混合模型家族：仅将稠密核心常驻内存，专家权重以固定步幅打包进 .qpack 容器，从 SSD 按需流式读取并配合 LRU 专家缓存，使 35B/80B 模型在低内存设备（含 iPhone）上运行。提供 Swift 包、CLI（chat/generate/repack）、回环 OpenAI 兼容服务器与 iPhone 应用四种使用方式；前向传播各层经 mlx-lm 参考实现逐层验证。仅支持 Apple Silicon，macOS 14+/iOS 17+，模型容器需较大 SSD 空间。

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

- 专家权重从 SSD 流式读取，35B 模型峰值内存约 3.5 GiB
- swiftlet-server 提供回环 OpenAI chat-completions API
- SwiftletCore 可嵌入 macOS/iOS 应用，支持流式输出与内存压力处理
- 各层前向传播经 mlx-lm 参考实现逐层验证，Metal 内核与 CPU 参考比对

## 适用场景

- 在内存有限的 Mac 或 iPhone 上本地运行 35B/80B MoE 模型对话
- 通过 OpenAI 兼容本地服务器接入任意聊天前端
- 将 SwiftletCore 嵌入自己的 iOS 应用实现端侧推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21: Swiftlet is a Swift + Metal runtime for the Qwen3-Next, Qwen3.5/3.6 and Qwen4
> L178: 3. **The server.** `swiftlet-server` speaks the OpenAI chat-completions API
> L171: 1. **The Swift package.** Add SwiftletCore to any macOS or iOS app and use

## 星数曲线

```mermaid
xychart-beta
    title "leonickson1/Swiftlet 星数(近 16 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 666 --> 703
    line [669, 670, 669, 670, 671, 672, 679, 682, 687, 688, 689, 692, 697, 699, 700, 700]
```

2026-11-29 669 → 2026-12-28 700（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `890af34e0378` · [字段定义](../../DATASET.md)*
