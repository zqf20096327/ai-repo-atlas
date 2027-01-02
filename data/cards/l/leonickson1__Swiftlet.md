# leonickson1/Swiftlet

⭐ 708 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/leonickson1/Swiftlet) · [官网](https://monishsoundarraj.com) · 个人维护

**在 Apple 设备低内存运行大型 Qwen MoE 模型的本地推理运行时**

用 Swift 与 Metal 实现的推理运行时，面向 Qwen3-Next/Qwen3.5/3.6/Qwen4 混合 MoE 模型家族。机制：仅将约 1.3 GB 的稠密核心常驻内存，路由专家权重重排为 .qpack 容器留在 SSD，按需经带 LRU 淘汰的专家缓存读取；75% 层用固定状态线性注意力，无增长 KV 缓存；前向全程用运行时编译的 Metal shader。提供 Swift 包、CLI、OpenAI 兼容回环服务器、Mac 聊天应用与 iPhone 应用五种使用方式。限制：仅支持 Apple Silicon、macOS 14+/iOS 17+，需要为模型容器预留 18–111 GB SSD 空间；180B 模型需源码构建。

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

- 稠密核心常驻 + SSD 专家流式读取，35B 模型约 3.5 GiB 内存运行，80B 约 3.6 GiB
- 专家按 fixed-stride blob 重排，读取一次专家恰为一次 pread，无 mmap
- 服务器实现 OpenAI chat-completions API，兼容任意 OpenAI 端点聊天 UI
- 逐层对照 mlx-lm 参考实现验证正确性，输出位级一致

## 适用场景

- 在 16 GB 内存 Mac 或 iPhone 上本地运行 35B 级 MoE 模型对话
- 为本地模型起一个 OpenAI 兼容端点接入现有聊天界面
- 把 SwiftletCore 嵌入自己的 macOS/iOS 应用实现流式生成

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b9afd4ef317b` · [字段定义](../../DATASET.md)*
