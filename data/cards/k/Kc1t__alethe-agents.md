# Kc1t/alethe-agents

⭐ 1,264 · TypeScript · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/Kc1t/alethe-agents) · [官网](https://alethe-agents.kc1t.com/) · 个人维护 · 中文 README

**本地优先桌面工作台：并行运行、组织与恢复多个编码 agent**

基于 Tauri/Rust/React/xterm.js 的跨平台桌面应用，为多个编码 agent 与 shell 提供统一工作区：每个 agent 运行在真实 PTY 中，支持分屏、持久布局与崩溃后恢复会话。应用集中管理各 agent 共享的 CLI、MCP 服务器与技能，提供 Claude Code→Codex 会话交接、插件系统（含目录与 SHA-256 校验）、Git/PR 面板，以及通过 alethe 技能实现的 lead-worker 编排。桌面应用免费开源，更新检查与用量轮询默认开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent 独立 PTY、会话与历史，Claude Code/Codex/Cursor/OpenCode 会话可恢复
- MCP 服务器集中管理：读取多 agent 配置、跨 agent 复制、验证连通
- alethe 编排技能：lead agent 分发任务给多个 worker，按 playbook 与成本条件调度
- 插件目录安装带 SHA-256 校验与信任对话框

## 适用场景

- 在多个仓库并行运行多个编码 agent 并保持会话不丢失
- 把 Claude Code 对话上下文交接给 Codex 继续工作
- 用 lead-worker 编排把重构任务分发给多个模型 worker
- 集中查看和管理机器上所有 agent 的 MCP 服务器与技能

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Run Claude Code, Codex, Copilot and your shells side by side — in one local-first desktop app.
> L47: **Alethe is a desktop workspace built for that.** Every agent runs in a real PTY inside a persistent
> L97: Agents can optionally be routed through 9router, a local proxy

## 星数曲线

```mermaid
xychart-beta
    title "Kc1t/alethe-agents 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1128 --> 1276
    line [1140, 1171, 1185, 1190, 1194, 1201, 1204, 1208, 1214, 1215, 1219, 1222, 1225, 1228, 1236, 1241, 1240, 1242, 1245, 1249, 1250, 1255, 1260, 1264, 1264]
```

2026-11-08 1,140 → 2026-12-08 1,264（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `bee99534c6e8` · [字段定义](../../DATASET.md)*
