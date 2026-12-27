# seeyaSisyphus/cyberslots

⭐ 166 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/seeyaSisyphus/cyberslots) · 个人维护 · 中文 README

**多引擎桌面 AI 编码 Agent 客户端：统一调度 8 个本地 CLI**

基于 Electron 的桌面（含移动 PWA）客户端，将本地的 Claude Code、Codex、Kimi Code、opencode、Oh My Pi、Pi、DSH、Antigravity 八个 AI 编码 Agent CLI 编排为一组工作流：跨引擎中途切换并交接上下文、通过内置 MCP 把任一引擎派生为子代理（任务卡片、权限转发、worktree 隔离）、2–3 模型盲写方案→交叉反驳→裁判合成的 Race 流程，并配 Shadow Git 回滚、Dev Browser、token/成本统计。零代理复用本地 CLI 的配置与认证；运行需 Node.js ≥22.19 且至少装有一个受支持的 CLI。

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

- 统一接入 8 个本地 CLI，中途切换引擎并自动交接上下文
- 跨引擎子代理：经内置 MCP 派发任务、权限转发与 worktree 隔离
- Multi-Model Race：盲写规划→交叉反驳→裁判合成→独立审计
- 手机 PWA 远程操控整个桌面工作台（LAN 直连或自建 relay）

## 适用场景

- 让多个模型对同一任务竞写方案并互相批驳后取长
- 把子任务并行派给不同引擎的子代理
- 在手机上远程查看、纠偏和审批桌面上的 Agent 任务
- 并行改动用 worktree 隔离并干净合并回主分支

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L21: **CyberSlots orchestrates the 8 local AI Agents you already use into one engineering team.** Make rivals challenge 
> L33: - **8 Engines, Direct Local CLI** — Supports **Claude Code, Codex, Kimi Code, opencode, Oh My Pi (omp), Pi, DeepSee

## 星数曲线

```mermaid
xychart-beta
    title "seeyaSisyphus/cyberslots 星数(近 12 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 180
    line [4, 5, 6, 8, 48, 85, 110, 122, 129, 156, 164, 164]
```

2026-12-13 4 → 2026-12-27 164（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d35c5942eb24` · [字段定义](../../DATASET.md)*
