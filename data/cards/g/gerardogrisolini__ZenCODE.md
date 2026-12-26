# gerardogrisolini/ZenCODE

⭐ 18 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/gerardogrisolini/ZenCODE) · [官网](https://github.com/gerardogrisolini/ZenCODE/blob/main/Docs/why-zen.md) · 个人维护

**原生 Swift 终端编码 Agent，单二进制支持多模型与子代理并行**

以单个原生 Swift 二进制发布的终端与 ACP 编码代理，不依赖 Node 运行时，运行于 macOS、Linux 与 WSL。核心机制：操作员/协调者/子代理共享实时聊天室并可在工作中对话；按能力值（1–10）将任务路由到满足要求的最低能力模型绑定；按需生成 Swift 包形式的工具；提供 /plan、/goal、/review 任务图工作流、BM25 本地项目记忆、/undo 变更回滚与 --jsonl 生命周期流供脚本与 CI 使用。模型接入任意 OpenAI 兼容端点、ChatGPT/Claude 订阅登录或本地 DS4 进程内运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 子代理运行中可通过 @coordinator/@all 实时对话
- 按能力值路由任务到最低满足要求的模型绑定
- 按需生成编译为 Swift 包的动态工具
- 支持 ACP stdio 接入 Xcode 27 等客户端

## 适用场景

- 在终端中让多个子代理并行修改代码并验证
- 把不同复杂度的任务路由到不同成本的模型
- 通过 Telegram 远程驱动常驻机器上的编码代理
- 用 --jsonl 把代理接入脚本和 CI 流水线

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **ZenCODE** is a native-Swift coding agent built around three ideas: sub-agents you
> L10: binary with no Node runtime, for the terminal and for ACP clients, including
> L29: - **Provider-agnostic** — any OpenAI-compatible endpoint (OpenRouter, local servers, any `/v1` API), or a browser s

## 星数曲线

```mermaid
xychart-beta
    title "gerardogrisolini/ZenCODE 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-26"]
    y-axis "stars" 12 --> 19
    line [14, 13, 15, 18, 18]
```

2026-11-27 14 → 2026-12-26 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e6e508aeda16` · [字段定义](../../DATASET.md)*
