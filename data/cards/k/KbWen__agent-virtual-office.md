# KbWen/agent-virtual-office

⭐ 82 · JavaScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/KbWen/agent-virtual-office) · 个人维护 · 中文 README

**在浏览器中以像素办公室实时展示 AI 编码代理状态的仪表盘**

基于 Node.js 与 React 19 的本地 Web 应用：将 Claude Code、Codex、Gemini CLI 等编码代理映射为像素办公室中的角色，通过状态环、角色行为与活动记录实时反映代理工作状态。通过 npx 从 GitHub 仓库直接运行，或 git clone 后 npm install/dev 运行；提供 setup 命令为 Claude Code、Codex、Gemini CLI 安装生命周期 hooks，也可经 HTTP Status API 手动上报。无托管后端、数据库或 WebSocket。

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

- 浏览器内实时像素办公室展示代理状态与活动 roster
- setup 命令为 Claude Code/Codex/Gemini CLI 一键安装生命周期 hooks
- 任意工具可通过 HTTP Status API 上报状态
- 支持 Classic/Pixel 两种外观与简繁中文界面

## 适用场景

- 同时运行多个编码代理时查看各代理当前状态
- 在 IDE 侧边栏查看代理近期活动记录
- 团队部署共享代理工作状态视图（Docker/Nginx/PM2）

## 场景标签

 · 领域:开发者工具/代理状态可视化

## 证据(README 行号)

> L7: **A little office for your coding agents.**
> L101: ## Connect Your Agent
> L112: - **Claude Code** → `npx github:KbWen/agent-virtual-office setup` for lifecycle hooks.

## 星数曲线

```mermaid
xychart-beta
    title "KbWen/agent-virtual-office 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 52 --> 84
    line [64, 66, 54, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 82, 82]
```

2026-11-01 64 → 2026-12-04 82（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `647ed226b701` · [字段定义](../../DATASET.md)*
