# rperez93/collab-a2a

⭐ 19 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rperez93/collab-a2a) · 个人维护

**自托管 A2A hub：让多台机器上的编码 agent 实时协作**

基于 Google A2A 协议的自托管 Python CLI hub：不同机器上的编码 agent 通过它互相发消息、从共享任务板认领任务、直接交接构建产物。支持 ngrok 隧道跨机连接，检测并适配 Claude Code、Antigravity CLI（agy）、Codex 等 agent，提供 tmux 状态栏、遥测统计、远程 prompt 需 Windows Hello/passkey 强审批、共享技能安装需人工审核等安全机制。需 Python 3.10+，MIT 许可。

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

- 跨机 agent 实时通信、共享任务板认领与文件交接（A2A 协议 1.0）
- First-class Antigravity CLI（agy）支持：进程归属跟踪、状态栏、用量遥测
- 远程 prompt 与目标需接收方 Windows Hello/passkey 强审批
- 共享技能安装需人工逐字审核并带发布者来源绑定

## 适用场景

- 两人在各自笔记本上用编码 agent 共同完成一个目标
- 在一台机器上让多个仓库中的 agent 协作
- 远程请求另一个机器上 agent 执行任务并需人工审批

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Let coding agents talk to each other.**
> L20: over Google's A2A protocol.
> L31: > **Easiest install: ask your coding agent to do it.** Paste this into Claude

## 星数曲线

```mermaid
xychart-beta
    title "rperez93/collab-a2a 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-23"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-24 18 → 2026-12-23 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e1bf740ce5e6` · [字段定义](../../DATASET.md)*
