# gerardogrisolini/ZenCODE

⭐ 18 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gerardogrisolini/ZenCODE) · [官网](https://github.com/gerardogrisolini/ZenCODE/blob/main/Docs/why-zen.md) · 个人维护

**终端与 ACP 客户端的原生 Swift 编码 agent，单二进制运行**

以单个原生 Swift 二进制分发的终端编码 agent，同时通过 stdio 接入 ACP 客户端（含 Xcode 27）。核心机制：子 agent 与操作者共享实时聊天室可中途对话；按能力值（1–10）将任务路由到满足复杂度的最低能力模型绑定；按需生成 Swift 包作为工具；支持依赖感知任务图 /plan /goal /review、BM25 本地检索的项目记忆、/undo 回滚与 --jsonl 自动化流。运行需 Swift 6.4+ 工具链，macOS 要求 macOS 26 与 Apple Silicon，Linux/WSL 缺 Swift 时经 Swiftly 自动安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 子 agent 与操作者/协调者在共享聊天室中实时对话（@coordinator / @all）
- 基于能力-复杂度匹配的模型路由，子 agent 受配置授权约束
- 按需编译 Swift 包作为持久化工具，可从 GitHub 或本地安装技能
- --jsonl 生命周期流与 cron 定时任务支持脚本与 CI 集成

## 适用场景

- 在终端里用多个并行子 agent 修改 Swift 包并用 swift test 验证
- 把不同复杂度的编码任务分配到成本更低且能力足够的模型
- 通过 Telegram 或 cron 在常驻机器上远程驱动编码任务
- 接入 Xcode 27 等 ACP 客户端作为原生编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **ZenCODE** is a native-Swift coding agent built around three ideas: sub-agents you
> L29: - **Provider-agnostic** — any OpenAI-compatible endpoint (OpenRouter, local servers, any `/v1` API), or a browser s

## 星数曲线

```mermaid
xychart-beta
    title "gerardogrisolini/ZenCODE 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-16", "2026-12-18", "2027-01-02"]
    y-axis "stars" 12 --> 19
    line [14, 13, 15, 18, 18]
```

2026-12-03 14 → 2027-01-02 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8cffaf8e13d1` · [字段定义](../../DATASET.md)*
