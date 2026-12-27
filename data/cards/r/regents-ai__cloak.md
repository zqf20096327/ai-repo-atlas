# regents-ai/cloak

⭐ 19 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/regents-ai/cloak) · [官网](https://regents.sh/cloak) · 组织维护

**隐私优先的本地 AI 桌面应用：本地聊天、匿名云推理与加密钱包**

Cloak 是一款开源桌面应用（macOS/Windows/Linux），用于在本机使用 AI：通过 MLX、llama.cpp 等本地运行时进行离线文档问答，也提供经 Tor 路由的匿名云推理（NEAR AI TEE、Venice AI、zkAPI 等）路线。核心机制包括三档连接安全配置（Local only/Anon only/All modes）、沙箱化 Linux microVM、提示词改写、Private Data Mask 与以太坊隐私钱包（RAILGUN、Privacy Pools、Zcash）。本地聊天免费无账号，未完成独立安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地推理支持 MLX（vmlx-swift）、nanoattention（Zig+Metal）与 CUDA/Vulkan llama.cpp
- 三档连接安全配置与 Tor 路由的匿名云推理路线
- SHA-256 校验的按需运行时包与临时无网卡 Linux microVM
- 内置以太坊/Zcash 隐私钱包与 x402/USDC 支付路线

## 适用场景

- 离线对本地文档提问且数据不出本机
- 向云模型发送片段前做提示词改写与 Tor 匿名化
- 为 agent 操作管理隐私支付钱包
- 按隐私档位切换本地/匿名/全连接聊天模式

## 场景标签

`文档问答` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: Cloak is an open-source desktop app for working with AI on your own computer. Ask about a document offline, send a s
> L28: |Local AI|Work with your own files. Select a project and check which sources the model used.|
> L119: |**1. Local** (`⌘1`)|On-device (`vmlx-swift` MLX, `nanoattention` Zig+Metal, Metal/Vulkan/CUDA `llama.cpp` + `libm

## 星数曲线

```mermaid
xychart-beta
    title "regents-ai/cloak 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3 --> 20
    line [4, 5, 6, 9, 10, 12, 14, 16, 17, 18, 19, 19]
```

2026-12-03 4 → 2026-12-27 19（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f3af011a0426` · [字段定义](../../DATASET.md)*
