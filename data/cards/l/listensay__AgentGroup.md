# listensay/AgentGroup

⭐ 4 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/listensay/AgentGroup) · 个人维护 · 中文 README

**桌面群聊应用：让多个本地 AI CLI 协作开发**

基于 Tauri（Rust + React/TypeScript）的桌面群聊应用，将本地 AI CLI（Codex、Claude Code、Agy）接入同一群组协作：项目映射本地目录，机器人通过 @name 分派任务、复用 CLI 会话、跨 Git worktree 并行工作；提供内嵌实时终端、Git diff 审查、任务队列与断点恢复、自动重试（最多 3 次）与自动更新。需 Node.js 22.12+、npm、Rust 及至少一个已登录的受支持 CLI。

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

- 多机器人 @name 分派、按角色互派任务、多轮返工与审查
- 每个群组绑定主目录或 Git worktree，读写任务并行/串行调度
- 聊天气泡内嵌实时 CLI 终端与 Git diff 审查
- 中断任务恢复与网络错误自动重试

## 适用场景

- 让多个 AI CLI 机器人围绕同一个代码仓库协作改代码
- 用 Git worktree 并行跑多个互不冲突的任务
- 在聊天界面直接查看 CLI 输出与分支 diff

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A desktop group chat app that brings multiple local AI CLIs (Codex, Claude Code, Agy) together to collaborate. Each 
> L42: - Node.js 22.12+, npm, and Rust stable

## 星数曲线

```mermaid
xychart-beta
    title "listensay/AgentGroup 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `19745451821a` · [字段定义](../../DATASET.md)*
