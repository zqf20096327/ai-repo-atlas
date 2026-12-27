# leonickson1/Swiftlet

⭐ 700 · Swift · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/leonickson1/Swiftlet) · 个人维护

**在 Apple 设备低内存下运行大型 Qwen MoE 模型的本地推理运行时**

Swiftlet 是 Swift + Metal 编写的运行时，针对 Qwen3-Next/Qwen3.5-3.6/Qwen4 MoE 混合架构模型：常驻内存仅保留约 1.3 GB 的密集核心，将路由专家权重按 .qpack 容器存于 SSD 并按需流式读取，配合 LRU 专家缓存，使 35B/80B 4-bit 模型可在 3.5 GiB 左右峰值内存运行，包括 iPhone。以 Swift 库、CLI、OpenAI 兼容 loopback 服务器和嵌入 SwiftletCore 的 iPhone 应用四种形态提供。限制：仅支持 Apple Silicon（macOS 14+/iOS 17+），Qwen4 需源码构建，8-bit 版速度较低。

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

- 专家权重流式读取：密集核心常驻 + .qpack 容器单次 pread 取专家 + LRU 缓存
- 35B/80B 4-bit 模型峰值 RAM 约 3.5-3.9 GiB，35B 可在 iPhone 上约 2.5 GB RAM 运行
- swiftlet-server 提供 OpenAI chat-completions 兼容的 loopback API
- 逐层对照 mlx-lm 参考实现做正确性验证，缓存开关输出逐 token 一致

## 适用场景

- 在内存有限的 MacBook 或 iPhone 上本地运行 35B/80B Qwen MoE 模型
- 通过 OpenAI 兼容端点把本地模型接入任意聊天 UI
- 用 SwiftletCore 在 macOS/iOS 应用中嵌入流式本地推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L21: Swiftlet is a Swift + Metal runtime for the Qwen3-Next, Qwen3.5/3.6 and Qwen4
> L164: 3. **The server.** `swiftlet-server` speaks the OpenAI chat-completions API

## 星数曲线

```mermaid
xychart-beta
    title "leonickson1/Swiftlet 星数(近 15 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 666 --> 703
    line [669, 670, 669, 670, 671, 672, 679, 682, 687, 688, 689, 692, 697, 699, 700]
```

2026-11-28 669 → 2026-12-27 700（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `04bfd8303128` · [字段定义](../../DATASET.md)*
