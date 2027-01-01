# seeyaSisyphus/cyberslots

⭐ 176 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/seeyaSisyphus/cyberslots) · 个人维护 · 中文 README

**统一调度 8 个本地 AI 编码 CLI 的桌面/手机工作台**

基于 Electron 的桌面客户端，把用户已安装的本地 CLI（claude、codex、kimi、opencode、omp、pi、dsh、agy）编排为一个工程团队：多模型竞速（盲写计划→交叉驳斥→评审综合→构建→独立审计）、经内置 MCP 跨引擎派发子代理、会话中途无损切换引擎并自动交接上下文。复用各 CLI 自身的配置与鉴权，不设代理层；配套 Shadow Git 回滚、Git Worktree 隔离、Dev Browser、移动端 PWA 远程操控。使用前提是本机至少装有一个受支持的 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 8 个本地 CLI 引擎，中途切换自动交接上下文
- 多模型竞速流程：盲写规划、交叉驳斥、评审综合、独立审计与分阶段成本统计
- 经内置 MCP 跨引擎派发子代理（任务卡片、权限转发、worktree 隔离）
- 移动端 PWA 扫码远程操控整个桌面工作台

## 适用场景

- 把多个编码 agent 组成团队并行处理子任务
- 让 2-3 个模型就同一方案互相驳斥再综合
- 在手机上远程查看和控制电脑上的编码会话
- 用 worktree 隔离并行编辑并合并回主分支

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L29: **CyberSlots orchestrates the 8 local AI Agents you already use into one engineering team.** Make rivals challenge 
> L62: - **8 Engines, Direct Local CLI** — Supports **Claude Code, Codex, Kimi Code, opencode, Oh My Pi (omp), Pi, DeepSee
> L41: Grab a prebuilt installer from **GitHub Releases (latest)** — no Node.js required. Just make sure you have at least

## 星数曲线

```mermaid
xychart-beta
    title "seeyaSisyphus/cyberslots 星数(近 15 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 193
    line [4, 5, 6, 8, 48, 85, 110, 122, 129, 156, 164, 166, 172, 173, 176]
```

2026-12-13 4 → 2027-01-01 176（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8a1235a4e9bd` · [字段定义](../../DATASET.md)*
