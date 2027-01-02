# leonickson1/Swiftlet

⭐ 708 · Swift · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/leonickson1/Swiftlet) · [官网](https://monishsoundarraj.com) · 个人维护

**让 Apple 设备本地运行 35B/80B Qwen MoE 模型的 Swift+Metal 推理运行时**

面向 Qwen3-Next、Qwen3.5/3.6、Qwen4 等 MoE 混合模型家族的 Swift + Metal 运行时：仅将小型稠密核心常驻内存，路由专家权重按需从 SSD 流式读取（.qpack 容器 + LRU 专家缓存），使 35B/80B 模型以数 GiB 峰值内存运行于 Mac 与 iPhone。提供 Swift 包、CLI、OpenAI 兼容的本地服务器、Mac 聊天应用（macai 改版）及嵌入 SwiftletCore 的 iPhone 应用五种使用方式。要求 Apple Silicon、macOS 14+/iOS 17+。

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
- 本地服务器实现 OpenAI chat-completions API，兼容现有聊天 UI
- Metal 运行时编译 shader，同一代码可发布到 iOS
- 每层前向传播对照 mlx-lm 参考实现做正确性验证

## 适用场景

- 在低内存 Mac 上运行 35B/80B 本地大模型
- 为 iOS 应用嵌入本地 MoE 模型推理能力
- 通过 OpenAI 兼容本地服务器接入现有聊天前端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L25: Swiftlet is a Swift + Metal runtime for the Qwen3-Next, Qwen3.5/3.6 and Qwen4
> L228: 3. **The server.** `swiftlet-server` speaks the OpenAI chat-completions API

## 星数曲线

```mermaid
xychart-beta
    title "leonickson1/Swiftlet 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 666 --> 711
    line [669, 670, 671, 672, 679, 682, 687, 688, 689, 692, 697, 699, 700, 705, 706, 708, 708]
```

2026-12-04 669 → 2027-01-02 708（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `955471bf30df` · [字段定义](../../DATASET.md)*
