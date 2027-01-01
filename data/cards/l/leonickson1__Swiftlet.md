# leonickson1/Swiftlet

⭐ 708 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/leonickson1/Swiftlet) · [官网](https://monishsoundarraj.com) · 个人维护

**在 Apple 设备上低内存本地运行大型 Qwen MoE 模型的推理运行时**

用 Swift 与 Metal 实现的 Qwen3-Next/Qwen3.5/3.6/Qwen4 MoE 混合模型家族本地运行时：仅将稠密核心常驻内存，路由专家权重打包进 .qpack 容器存放于 SSD，按需经 LRU 缓存流式读取，使 35B/80B 模型能在数 GiB 内存下解码。以 Swift 包、CLI、OpenAI 兼容 loopback 服务器和嵌入 SwiftletCore 的 iPhone 应用四种形式提供。仅覆盖该 Qwen 模型家族，需 Apple Silicon 与 macOS 14+/iOS 17+。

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

- 稠密核心常驻+专家权重 SSD 流式读取，35B 在 iPhone 上约 2.5 GB 内存运行
- 专家打包为固定步长 blob，单次 pread 读取，LRU 缓存命中 83-92%
- swiftlet-server 提供 OpenAI chat-completions 兼容接口
- 逐层对照 mlx-lm 参考实现做正确性验证，输出与缓存开关无关

## 适用场景

- 在低内存 Mac 或 iPhone 上本地对话 35B/80B Qwen 模型
- 为 iOS 应用嵌入 SwiftletCore 提供本地流式聊天
- 接任意 OpenAI 兼容聊天界面使用本地模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L25: Swiftlet is a Swift + Metal runtime for the Qwen3-Next, Qwen3.5/3.6 and Qwen4
> L217: 3. **The server.** `swiftlet-server` speaks the OpenAI chat-completions API
> L161: Requirements: Apple Silicon, macOS 14+ or iOS 17+, and free SSD space for the

## 星数曲线

```mermaid
xychart-beta
    title "leonickson1/Swiftlet 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 666 --> 711
    line [669, 670, 671, 672, 679, 682, 687, 688, 689, 692, 697, 699, 700, 705, 706, 708]
```

2026-12-03 669 → 2027-01-01 708（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0250b7fc6272` · [字段定义](../../DATASET.md)*
