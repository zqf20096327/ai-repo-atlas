# leonickson1/Swiftlet

⭐ 692 · Swift · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/leonickson1/Swiftlet) · 个人维护

**在 Apple 设备本地运行大参数 Qwen MoE 模型的 Swift/Metal 运行时**

Swiftlet 是面向 Qwen3-Next、Qwen3.5/3.6 与 Qwen4 MoE 混合模型的 Swift + Metal 推理运行时，由 Monish Soundar Raj 开发。机制：仅将密集核心（attention/DeltaNet/routers/embeddings，约 1.3 GB）常驻内存，路由专家权重以固定步长打包为 .qpack 容器，从 SSD 按 pread 按需流式读取并做 LRU 缓存；前向全程用运行时编译的 Metal shader，75% 层用 Gated DeltaNet 线性注意力，无增长 KV cache。提供 Swift 包、CLI、OpenAI 兼容回环服务器与 iPhone 应用四种使用方式。限制：仅支持 Apple Silicon、macOS 14+/iOS 17+，需大容量 SSD 空间，长 prompt prefill 速度慢。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 专家权重从 SSD 流式读取，35B/80B 4-bit 模型峰值 RAM 3.5–3.6 GiB
- swiftlet-server 提供 OpenAI chat-completions 兼容 API
- 每层前向与 mlx-lm 参考实现逐层验证，Metal kernel 对 CPU 参考输出一致
- 提供 Swift 包（SwiftletCore）、CLI 与开源 iPhone 应用 localLLM

## 适用场景

- 在低内存 Mac 或 iPhone 上本地运行 35B/80B Qwen MoE 模型
- 在本地 chat UI 中接入 OpenAI 兼容端点使用流式本地模型
- 在 macOS/iOS 应用中嵌入 SwiftletCore 做本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21: Swiftlet is a Swift + Metal runtime for the Qwen3-Next, Qwen3.5/3.6 and Qwen4
> L167: 3. **The server.** `swiftlet-server` speaks the OpenAI chat-completions API

## 星数曲线

```mermaid
xychart-beta
    title "leonickson1/Swiftlet 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 664 --> 694
    line [666, 668, 669, 670, 669, 670, 671, 672, 679, 682, 687, 688, 689, 692]
```

2026-11-25 666 → 2026-12-24 692（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9208dfb493bd` · [字段定义](../../DATASET.md)*
