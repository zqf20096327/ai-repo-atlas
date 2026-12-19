# seeyaSisyphus/cyberslots

⭐ 48 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/seeyaSisyphus/cyberslots) · 个人维护 · 中文 README

**统一管理 8 种本地 AI 编码 CLI 的桌面/移动工作台**

基于 Electron 的桌面客户端（附移动 PWA），将 Claude Code、Codex、Kimi Code、opencode、Oh My Pi、Pi、DeepSeek Harness、Antigravity 共 8 个本地 CLI 聚合到一个工作台：复用本地 CLI 配置与认证，支持聊天中途切换引擎并自动交接上下文，通过内置 MCP 让任一引擎派生其他引擎作为子代理（含任务卡、权限转发与 worktree 隔离）。另提供多模型竞赛流程、Shadow Git 回滚、内置浏览器与 Computer Use、代码编辑器与 token/成本统计。运行需 Node.js 22.19+ 且本地装有至少一个受支持 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 8 个本地 CLI 引擎，零代理复用本地配置与认证，中途切换引擎自动交接上下文
- 跨引擎子代理（XAgent）：经内置 MCP 派生其他引擎，带 worktree 隔离与权限转发
- 多模型竞赛流程：盲规划→交叉反驳→裁决→构建→独立审计，含分阶段成本统计
- Shadow Git 逐轮快照实现一键回滚，Git Worktree 隔离并行编辑

## 适用场景

- 在一处桌面/手机客户端同时操作多个 AI 编码 CLI 会话
- 让不同引擎的模型并行规划、交叉评审后再实现同一任务
- 通过手机 QR 码远程控制桌面上的编码会话并审批工具调用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: - **8 Engines, Direct Local CLI** — Supports **Claude Code, Codex, Kimi Code, opencode, Oh My Pi (omp), Pi, DeepSee
> L19: - **Cross-Engine Subagents (XAgent) & Native Orchestration** — Any engine can spawn any other engine as a subagent 
> L126: **Prerequisites**: Node.js `>= 22.19` (or `>= 24`) and at least one supported CLI installed locally (`claude` / `c

## 星数曲线

```mermaid
xychart-beta
    title "seeyaSisyphus/cyberslots 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 9
    line [4, 5, 6, 8]
```

2026-12-13 4 → 2026-12-19 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `015bc221e76c` · [字段定义](../../DATASET.md)*
