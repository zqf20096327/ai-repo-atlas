# SmooAI/smooth

⭐ 29 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/SmooAI/smooth) · [官网](https://smoo.ai) · 组织维护

**单机编排多个编码 AI Agent 的 CLI：统一任务列表、消息与构建队列**

一个二进制命令行工具 th，在同一台机器上协调 Claude Code、Codex、OpenCode、Cursor、Antigravity 等编码 Agent：通过共享任务列表（Pearls）、跨厂商 Agent 邮件、上下文耗尽时的交接（handoff）、构建队列与缓存、测试结果核验（attested checks）解决多 Agent 并行运行时的冲突问题。本地存储数据，无需账号，MIT 许可。支持通过 skills 与 MCP server 让 Agent 自主调用这些能力，另提供 SmoothFlow 后台会话管理与 macOS 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨厂商 Agent 共享任务列表（Pearls）与依赖管理
- Agent 间消息（th msg）与上下文交接（handoff）
- 构建队列按内存/CPU 排队重命令，跨 worktree 构建缓存
- th attest 自行运行检查并将结果记录到 GitHub commit

## 适用场景

- 在同一台机器同时运行多个编码 Agent 而互不干扰
- 给多个不同厂商的 Agent 指派同一目标组成团队
- 长时间项目让 Agent 共享计划与笔记并只向人请求决策

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: smooth: coordinate teams of AI agents. One binary.
> L7: **Smooth lets you run many coding agents on one machine without them tripping over each other.**
> L9: Claude Code, Codex, OpenCode and Cursor each work well alone. Run several at once and they pick up the same job, los

## 星数曲线

```mermaid
xychart-beta
    title "SmooAI/smooth 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 30
    line [11, 21, 25, 29]
```

2026-12-28 11 → 2027-01-01 29（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bb620c0501c4` · [字段定义](../../DATASET.md)*
