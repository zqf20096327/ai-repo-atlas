# gerardogrisolini/ZenCODE

⭐ 18 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/gerardogrisolini/ZenCODE) · [官网](https://github.com/gerardogrisolini/ZenCODE/blob/main/Docs/why-zen.md) · 个人维护

**终端与 ACP 客户端的 Swift 原生 coding agent，单二进制**

以单个原生 Swift 二进制发布的终端 coding agent，无 Node 运行时，支持 macOS、Linux、WSL 乃至树莓派。核心机制包括：子代理运行中可通过共享聊天室与其对话；按能力等级（1–10）把任务路由到满足复杂度的最低配模型绑定；按需生成 Swift 包作为持久化工具。另支持依赖感知任务图（/plan /goal /review）、BM25 本地检索的项目记忆、/undo 变更回滚、--jsonl 流供脚本与 CI 自动化，以及语音与 Telegram 远程驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 子代理共享聊天室，运行中可 @coordinator/@all 对话
- 能力路由：按任务复杂度匹配最低够用的模型绑定
- 按需编译 Swift 包作为进程外工具（Dynamic Swift Feature）
- 单原生二进制，无 Node 运行时，适配受限 ARM 设备

## 适用场景

- 在终端用自然语言驱动子代理并行修改 Swift 代码包
- 脚本/CI 中以 --jsonl 或一次性 prompt 无头调用 agent
- 在树莓派等低配设备上运行终端 coding agent
- 通过 Telegram 语音远程驱动常驻机器上的 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **ZenCODE** is a native-Swift coding agent built around three ideas: sub-agents you
> L29: - **Provider-agnostic** — any OpenAI-compatible endpoint (OpenRouter, local servers, any `/v1` API), or a browser s
> L30: - **One native binary** — a single compiled binary with no interpreter or Node event loop, suitable for constrained

## 星数曲线

```mermaid
xychart-beta
    title "gerardogrisolini/ZenCODE 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-27"]
    y-axis "stars" 12 --> 19
    line [14, 13, 15, 18, 18]
```

2026-11-28 14 → 2026-12-27 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `edb9ec3bc283` · [字段定义](../../DATASET.md)*
