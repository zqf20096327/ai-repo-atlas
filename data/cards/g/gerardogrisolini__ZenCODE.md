# gerardogrisolini/ZenCODE

⭐ 18 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/gerardogrisolini/ZenCODE) · [官网](https://github.com/gerardogrisolini/ZenCODE/blob/main/Docs/why-zen.md) · 个人维护

**终端与 ACP 的原生 Swift 编码代理，单二进制无 Node 运行时**

以单个原生 Swift 二进制发布的终端编码代理，同时通过 stdio 接入 ACP 客户端（含 Xcode 27）。核心机制：子代理运行时可经共享聊天室与其对话；按能力值（1–10）将任务路由到足够低的模型绑定；Builder 可按需生成 Swift 包形式的工具。运行限制：macOS 需 26+ 与 Apple Silicon，Linux/WSL 需 Swift 6.4+ 工具链，Git 为必需；推理始终在配置的云端、订阅或本地提供方执行，本进程不内置模型（DS4 为可选本地运行时）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 子代理并行工作，操作者可经 @coordinator/@all 实时对话干预
- 能力路由：任务复杂度匹配最低够用的模型绑定
- 工具可按需编译为 Swift 包（Dynamic Swift Feature），含 /undo 安全网
- 记忆检索默认本地 BM25，可选 llama.cpp 端点做语义排序

## 适用场景

- 在终端用自然语言驱动多子代理并行修改代码
- 把不同复杂度的任务分派给不同价位的模型绑定以控制成本
- 通过 ACP 将代理接入 Xcode 27 等客户端
- 经 Telegram 远程驱动常驻机器上的编码代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **ZenCODE** is a native-Swift coding agent built around three ideas: sub-agents you
> L10: binary with no Node runtime, for the terminal and for ACP clients, including
> L23: - **Capability-based routing** — each profile's model bindings carry a capability (1–10) and every task a complexit

## 星数曲线

```mermaid
xychart-beta
    title "gerardogrisolini/ZenCODE 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 11 --> 19
    line [12, 13, 14, 13, 15, 18, 18]
```

2026-11-22 12 → 2026-12-21 18（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `29513a8144c5` · [字段定义](../../DATASET.md)*
