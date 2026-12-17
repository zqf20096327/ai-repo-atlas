# xianyu-sheng/Xenon

⭐ 71 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/xianyu-sheng/Xenon) · [官网](https://github.com/xianyu-sheng/Xenon#readme) · 个人维护 · 中文 README

**可验证的 AI 编码代理框架：以证据账本核验每步声明**

Python 实现的 AI 编码代理运行框架（harness）：模型提出动作，确定性策略决定执行，所有工具调用记为类型化回执，声明须绑定账本事实才能交付；不可验证的工作记为债务或弃权。采用单循环内核与七条不变量，账本含哈希链、可字节级重放。可通过 MCP 双向集成：既能消费其他 MCP 服务器，也作为 MCP 服务器供 Claude Code 等调用，并提供审计其他代理日志的能力。要求 Python 3.10–3.12 与 Node.js 20+，README 标注为研究测试版，不建议生产使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- append-only 证据账本绑定声明与回执，哈希链防篡改、可重放
- 确定性策略拦截越权写入；git push 等破坏性命令需显式人工批准
- hollow-answer gate：不可验证的声明标记为弃权，不伪装为通过
- 双向 MCP：可注册进 Claude Code，也可审计 Claude Code/Codex/DeepSeek 会话日志

## 适用场景

- 需要每个'完成'声明都有可回放证据的编码任务
- 审计其他 AI 编码代理的会话日志与工作区差异
- 作为 MCP 服务器向其他代理提供验证与证据读取工具

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14:  The model proposes; it cannot turn an unverified effect into a delivery. Xenon records every tool call as a typed 
> L43: - **Bidirectional MCP**: Xenon consumes other MCP servers and **runs as one** for Claude Code and friends.
> L152: Requires **Python 3.10–3.12** and **Node.js 20+** (the interactive UI is a TypeScript front-end; the wheel ships i

## 星数曲线

```mermaid
xychart-beta
    title "xianyu-sheng/Xenon 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 54 --> 72
    line [56, 55, 56, 55, 56, 57, 56, 70, 71, 71]
```

2026-11-18 56 → 2026-12-17 71（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `da2714060ade` · [字段定义](../../DATASET.md)*
