# goldmar/openclaw-code-agent

⭐ 50 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/goldmar/openclaw-code-agent) · [官网](https://www.npmjs.com/package/openclaw-code-agent) · 个人维护

**OpenClaw 聊天插件：托管编排 Claude Code/Codex/OpenCode 编码代理**

面向 OpenClaw 用户的编码代理编排插件：将 Claude Code、Codex、OpenCode 作为受管后台会话运行，补充裸 CLI 缺少的能力——计划审批、会话生命周期（挂起/恢复/分叉/中断/跨 Gateway 重启恢复）、隔离 git worktree、合并与 PR 后续跟进、验证器驱动的目标循环。支持从 Telegram、Discord 等 OpenClaw 渠道发起任务并通过按钮审批，结果回传同一会话线程。要求 OpenClaw 2026.10.1 与 Node >=24.16.0。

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

- 计划→审批→执行的默认评审流程，三种 harness 共用同一审批 UX
- 委托式 worktree 隔离与合并/开 PR/丢弃决策按钮
- 持久化会话生命周期与 `agent_sessions`/`agent_stats` 状态与成本查看
- 每个后端运行在各自原生协议：Claude Agent SDK、Codex App Server、OpenCode server API

## 适用场景

- 从聊天渠道发起编码任务并在同一线程拿到合并结果或 PR
- 团队需要人工审批代理执行计划后再实施
- 用隔离 worktree 让代理改动不触碰主检出目录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: `openclaw-code-agent` (OCA) turns your OpenClaw chat into a control room for real coding agents. Claude Code, Codex,
> L21: - **Multiple harnesses, one control plane**. Claude Code, Codex, and OpenCode share the same tools, routing, notifi
> L96: openclaw plugins install openclaw-code-agent

## 星数曲线

```mermaid
xychart-beta
    title "goldmar/openclaw-code-agent 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-21", "2026-12-05"]
    y-axis "stars" 45 --> 51
    line [49, 46, 49, 50, 50]
```

2026-11-02 49 → 2026-12-05 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a4ee2d33fe96` · [字段定义](../../DATASET.md)*
