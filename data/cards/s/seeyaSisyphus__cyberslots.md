# seeyaSisyphus/cyberslots

⭐ 166 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/seeyaSisyphus/cyberslots) · 个人维护 · 中文 README

**桌面/移动端多引擎 AI 编程 Agent 编排客户端**

基于 Electron 的桌面客户端，将 8 个本地 AI 编程 CLI（Claude Code、Codex、Kimi Code、opencode、Oh My Pi、Pi、DeepSeek Harness、Antigravity）聚合为一个工作台：跨引擎会话切换与上下文交接、经 MCP 派发跨引擎子代理、多模型竞速（盲写计划→交叉驳斥→裁判综合→独立审计）、Shadow Git 每回合快照与 worktree 隔离、内置浏览器与代码编辑器。提供 Windows/macOS/Linux 安装包和手机 PWA 远程客户端；要求本地至少装有一个受支持 CLI，本产品通过 GitHub Releases 更新。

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

- 接入 8 个本地 CLI 引擎，复用其本地配置与认证，零代理
- 跨引擎子代理：任一引擎可经内置 MCP 派发其他引擎，带 worktree 隔离
- 多模型竞速流程：盲写规划、交叉驳斥、裁判综合、独立审计与分阶段成本统计
- 手机 PWA 扫码连接桌面，支持会话启动、中断干预与工具审批

## 适用场景

- 在桌面和手机上统一管理多个 AI 编程 CLI 的会话
- 让 2-3 个模型对同一方案做盲写竞速与交叉评审
- 并行子任务用不同引擎的子代理在隔离 worktree 中完成
- 审计代码时使用与编写代码不同的引擎/模型

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  One desktop &amp; mobile workbench for all your AI coding agents — race models, dispatch cross-engine subagents, an
> L60: - **8 Engines, Direct Local CLI** — Supports **Claude Code, Codex, Kimi Code, opencode, Oh My Pi (omp), Pi, DeepSee
> L48: **CyberSlots orchestrates the 8 local AI Agents you already use into one engineering team.** Make rivals challenge 

## 星数曲线

```mermaid
xychart-beta
    title "seeyaSisyphus/cyberslots 星数(近 13 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 182
    line [4, 5, 6, 8, 48, 85, 110, 122, 129, 156, 164, 166, 166]
```

2026-12-13 4 → 2026-12-29 166（+162）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0ec967d9d1e7` · [字段定义](../../DATASET.md)*
