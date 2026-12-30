# leonickson1/Swiftlet

⭐ 705 · Swift · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/leonickson1/Swiftlet) · [官网](https://monishsoundarraj.com) · 个人维护

**在 Apple 设备本地流式运行大 MoE Qwen 模型的推理运行时**

Swiftlet 是用 Swift 与 Metal 实现的推理运行时，面向 Qwen3-Next/Qwen3.5/Qwen3.6/Qwen4 混合 MoE 模型：仅将约 1.3 GB 的稠密核心常驻内存，路由专家权重以 .qpack 容器存放于 SSD，按需经 LRU 专家缓存流式读取，使 35B/80B 模型在低内存设备（含 iPhone）上运行。提供 Swift 包、CLI（chat/generate/repack）、本地 OpenAI 兼容服务器及嵌入 SwiftletCore 的 iPhone 应用。要求 Apple Silicon、macOS 14+ 或 iOS 17+，Apache 2.0 许可。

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

- 稠密核心常驻 + 专家权重从 SSD 流式读取，80B 模型峰值内存约 3.6 GiB
- swiftlet-server 提供 OpenAI chat-completions 兼容的本地接口
- 以 Swift 包形式嵌入 macOS/iOS 应用，带流式输出与内存压力处理
- 前向传播各层经 mlx-lm 参考实现逐层验证

## 适用场景

- 在 MacBook 上以低内存运行 35B/80B Qwen 模型
- 通过 OpenAI 兼容本地端点接入任意聊天 UI
- 在 iOS 应用中嵌入本地大模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L25: Swiftlet is a Swift + Metal runtime for the Qwen3-Next, Qwen3.5/3.6 and Qwen4
> L193: Swiftlet is a library first:
> L202: 3. **The server.** `swiftlet-server` speaks the OpenAI chat-completions API

## 星数曲线

```mermaid
xychart-beta
    title "leonickson1/Swiftlet 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 666 --> 708
    line [670, 669, 670, 671, 672, 679, 682, 687, 688, 689, 692, 697, 699, 700, 705]
```

2026-12-01 670 → 2026-12-30 705（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a732b743e75a` · [字段定义](../../DATASET.md)*
