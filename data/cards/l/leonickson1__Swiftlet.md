# leonickson1/Swiftlet

⭐ 682 · Swift · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/leonickson1/Swiftlet) · 个人维护

**在 Apple 设备本地运行大型 Qwen MoE 模型的 Swift+Metal 运行时**

Swiftlet 是面向 Qwen3-Next / Qwen3.5/3.6 / Qwen4 MoE 混合架构的 Swift + Metal 推理运行时，机制是仅常驻约 1.3 GB 的稠密核心，把数万个路由专家打包为 .qpack 容器按需从 SSD 流式读取，配合 LRU 专家缓存与运行时编译的 Metal 着色器，使 35B/80B 模型在低内存设备（含 iPhone）上运行。提供四种使用方式：Swift 包（SwiftletCore）、CLI（chat/generate/repack）、兼容 OpenAI chat-completions API 的本地服务器、以及嵌入 SwiftletCore 的开源 iPhone 应用。要求 Apple Silicon、macOS 14+/iOS 17+，Apache 2.0 许可。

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

- 稠密核心常驻 + 专家权重从 SSD 按需流式读取，35B 模型峰值内存 3.5 GiB
- 专家打包为 .qpack 固定步长容器，单个专家读取恰为一次 pread，无 mmap
- swiftlet-server 提供本地 OpenAI 兼容 chat-completions API
- 每层前向传播对照 mlx-lm 参考实现做验证测试

## 适用场景

- 在内存有限的 Mac 或 iPhone 上本地运行 35B/80B 级别 Qwen 模型
- 给支持 OpenAI 兼容端点的聊天界面接入本地流式模型
- 在 macOS/iOS 应用中嵌入 SwiftletCore 做本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21: Swiftlet is a Swift + Metal runtime for the Qwen3-Next, Qwen3.5/3.6 and Qwen4
> L161: 3. **The server.** `swiftlet-server` speaks the OpenAI chat-completions API
> L42: That is also where Swiftlet beats a general-purpose runtime. The 35B on the

## 星数曲线

```mermaid
xychart-beta
    title "leonickson1/Swiftlet 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-20"]
    y-axis "stars" 665 --> 683
    line [667, 666, 668, 669, 670, 669, 670, 671, 672, 679, 682]
```

2026-11-21 667 → 2026-12-20 682（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cad3654a0e69` · [字段定义](../../DATASET.md)*
