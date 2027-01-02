# herhu/silicon-harness

⭐ 3 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/herhu/silicon-harness) · [官网](https://lmstudio.ai/hernanhumana/silicon-harness) · 个人维护

**为 LM Studio 本地 agent 提供 KV 压缩与 macOS 灵动岛 HUD**

面向 LM Studio Desktop 与 Bionic 用户的本地 agent 代理层：以 Rust Tokio 常驻进程实现 KV 安全的上下文压缩、思考循环看门狗与跨会话 SQLite FTS5 记忆；作为 LM Studio 插件安装，亦可通过 stdio JSON-RPC 以 MCP 形式向 Bionic 暴露 5 个记忆/计划工具；附带原生 SwiftUI 的 macOS 灵动岛 HUD（Colo），显示遥测并提供快捷操作。限 macOS 14+ 使用 HUD，平台支持 macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KV 安全上下文压缩与思考循环看门狗（Rust Tokio 常驻进程）
- 跨会话 SQLite FTS5 记忆，Desktop 与 Bionic 共享同一 memory.sqlite
- 作为 LM Studio 插件运行，或以 MCP 模式（--mcp --memory-only）接入 Bionic
- Colo：零外部依赖的原生 macOS 灵动岛 HUD 与可分离 CRT 宠物

## 适用场景

- 本地长对话 agent 上下文膨胀导致 TTFT 过长时做压缩
- 在 LM Studio Desktop 与 Bionic 之间共享记忆与计划
- 在 MacBook 灵动岛实时查看 token 流与 KV 复用指标

## 场景标签

 · 领域:LLM 基础设施/本地推理工具链

## 证据(README 行号)

> L5:  Fast, KV-cache-friendly agent harness for LM Studio Desktop &amp; LM Studio Bionic — powered by a persistent Pure R
> L134: > **Companion, not replacement:** Bionic always runs its own built-in agent loop, system prompt, context manager, 

## 星数曲线

```mermaid
xychart-beta
    title "herhu/silicon-harness 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5da6f36e3ffc` · [字段定义](../../DATASET.md)*
