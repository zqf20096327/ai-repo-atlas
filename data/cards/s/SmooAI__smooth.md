# SmooAI/smooth

⭐ 29 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/SmooAI/smooth) · [官网](https://smoo.ai) · 组织维护

**单机多 AI 编码代理的协调 CLI：共享任务与队列**

Rust 编写的命令行工具 `th`，用于在同一台机器上同时运行多个编码代理（Claude Code、Codex、OpenCode、Cursor、Antigravity）时协调它们的工作：共享任务列表（Pearls）、跨供应商代理消息、上下文满载时交接会话、构建队列与构建缓存、多代理团队、代理可自查并记录结果的校验机制（attest）。数据保存在本机，无需账号。提供 skills 与 MCP server 供代理调用。Windows 需 WSL，Intel Mac 需源码构建。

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

- Pearls 共享任务列表与跨供应商代理消息（agent mail）
- 构建队列按内存/CPU 空闲调度重命令，构建缓存跨 worktree 复用
- attested checks：`th` 自行运行检查并将结果记录到 GitHub 对应 commit
- 通过 skills 与 MCP server 让代理自主调用全部功能

## 适用场景

- 在同一台机器同时运行多个不同厂商的编码代理而不互相冲突
- 长周期多代理项目：共享计划、看板与交接会话
- 协调多 worktree 的 Rust/重编译缓存与测试队列

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: smooth: coordinate teams of AI agents. One binary.
> L7: **Smooth lets you run many coding agents on one machine without them tripping over each other.**
> L9: Claude Code, Codex, OpenCode and Cursor each work well alone. Run several at once and they pick up the same job, los

## 星数曲线

```mermaid
xychart-beta
    title "SmooAI/smooth 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 30
    line [11, 21, 25, 29, 29]
```

2026-12-28 11 → 2027-01-02 29（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8496bc3e7a22` · [字段定义](../../DATASET.md)*
