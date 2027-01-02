# salmanzafar949/claude-code-handoff

⭐ 5 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/salmanzafar949/claude-code-handoff) · 个人维护

**Claude Code 上下文压缩前的 handoff 接续插件**

一个 Claude Code 插件：在会话接近自动压缩点（默认 90%）时，让正在工作的 agent 自己按固定模板（目标、决策、已完成、进行中、下一步）写一份 Markdown handoff 文件，随后上下文清除为该文件，agent 从中继续；也支持在新会话用 /takeoff 从最新 handoff 恢复。基于 hooks（session.compact/measure 等）实现，压缩失败时回退到 Claude Code 原生摘要。纯本地运行，无网络调用。要求 Claude Code 2.1.275 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 自写 handoff 文件并在压缩前接管上下文清除
- 提供 /handoff 与 /takeoff 两个手动命令
- 基于 Claude Code hooks 实现，网络调用为零
- 附带可本地运行的基准脚本 node bench/benchmark.mjs

## 适用场景

- 长会话压缩后避免丢失已做的决策与下一步
- 在新会话中从上一会话的 handoff 继续工作
- 降低接近满上下文会话的每轮 token 消耗

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: **handoff** changes who writes that summary. Before the context is full, the agent that did the work
> L114: In Claude Code (2.1.275 or later):
> L141: 1. **It watches the context.** After each turn it compares the context size with Claude Code's own

## 星数曲线

```mermaid
xychart-beta
    title "salmanzafar949/claude-code-handoff 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-04 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `875333c44dfa` · [字段定义](../../DATASET.md)*
