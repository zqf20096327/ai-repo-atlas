# leonickson1/Swiftlet

⭐ 699 · Swift · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/leonickson1/Swiftlet) · 个人维护

**在 Apple 设备本地运行大型 Qwen MoE 模型的 Swift+Metal 流式运行时**

面向 Qwen3-Next/Qwen3.5/3.6/Qwen4 MoE 混合模型的 Swift + Metal 本地推理运行时：仅将约 1.3 GB 的稠密核心常驻内存，把数万个路由专家打包进 .qpack 容器按需从 SSD 读取，配合 LRU 专家缓存与运行时编译的 Metal 着色器，使 35B/80B 4-bit 模型可在低内存设备（含 iPhone）上解码。提供 Swift 包、CLI、OpenAI 兼容本地服务器与 iPhone 应用四种使用方式；前向传播各层经 mlx-lm 参考实现逐层校验。要求 Apple Silicon、macOS 14+/iOS 17+，权重另 行下载。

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

- 稠密核心常驻内存、专家权重从 SSD 按需流式读取，35B/80B 峰值 RAM 约 3.5 GiB
- swiftlet-server 提供 OpenAI chat-completions 兼容的本地回环 API
- 各层输出与 mlx-lm 参考实现逐层比对验证，专家缓存开关输出逐 token 一致
- 提供 Swift 包、CLI、服务器与开源 iPhone 应用（localLLM）四种使用方式

## 适用场景

- 在内存有限的 Mac 或 iPhone 上本地运行 35B/80B Qwen MoE 模型
- 为 OpenAI 兼容的聊天前端提供本地流式推理后端
- 在 iOS 应用中通过 SwiftletCore 嵌入本地大模型对话能力

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21: Swiftlet is a Swift + Metal runtime for the Qwen3-Next, Qwen3.5/3.6 and Qwen4
> L160: Swiftlet is a library first:
> L169: 3. **The server.** `swiftlet-server` speaks the OpenAI chat-completions API

## 星数曲线

```mermaid
xychart-beta
    title "leonickson1/Swiftlet 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 665 --> 702
    line [668, 669, 670, 669, 670, 671, 672, 679, 682, 687, 688, 689, 692, 697, 699]
```

2026-11-27 668 → 2026-12-26 699（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e8fa1541d08a` · [字段定义](../../DATASET.md)*
