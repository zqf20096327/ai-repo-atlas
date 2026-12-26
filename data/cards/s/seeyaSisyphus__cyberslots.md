# seeyaSisyphus/cyberslots

⭐ 164 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/seeyaSisyphus/cyberslots) · 个人维护 · 中文 README

**统一管理 8 个 AI 编程 CLI 的桌面工作台：跨引擎调度子代理与多模型竞赛**

基于 Electron 的桌面（含移动 PWA）客户端，将本地的 Claude Code、Codex、Kimi Code、opencode、Oh My Pi、Pi、DeepSeek Harness、Antigravity 八个 CLI 统一到一个界面：复用本地 CLI 配置与登录、聊天中途切换引擎并保留上下文、通过内置 MCP 让任一引擎把其他引擎派生为子代理（worktree 隔离、权限转发）、多模型竞赛流水线（并行规划→交叉反驳→裁决→构建→审计）。需 Node.js ≥22.19 与至少一个支持的本地 CLI。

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

- 统一接入 8 个本地编程 agent CLI，复用其本地配置与认证
- 跨引擎子代理（XAgent）：经内置 MCP 派生其他引擎，带 worktree 隔离与自动返回
- 多模型竞赛：并行盲规划、交叉反驳、裁决综合、独立审计与分阶段成本统计
- Shadow Git 每轮快照一键回滚，移动 PWA 远程控制桌面会话

## 适用场景

- 在同一桌面客户端管理多个 AI 编程 CLI 并中途切换引擎
- 让不同引擎的 agent 并行做规划并互相批评后取长补短
- 通过手机 PWA 远程启动会话、审批工具调用、查看 diff
- 用 Shadow Git 与 worktree 隔离并行修改并干净合回分支

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: - **8 Engines, Direct Local CLI** — Supports **Claude Code, Codex, Kimi Code, opencode, Oh My Pi (omp), Pi, DeepSee
> L20: - **Cross-Engine Subagents (XAgent) & Native Orchestration** — Any engine can spawn any other engine as a subagent 

## 星数曲线

```mermaid
xychart-beta
    title "seeyaSisyphus/cyberslots 星数(近 11 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 180
    line [4, 5, 6, 8, 48, 85, 110, 122, 129, 156, 164]
```

2026-12-13 4 → 2026-12-26 164（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7543f7ea71af` · [字段定义](../../DATASET.md)*
