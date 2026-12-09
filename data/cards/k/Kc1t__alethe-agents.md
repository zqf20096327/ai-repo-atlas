# Kc1t/alethe-agents

⭐ 1,264 · TypeScript · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/Kc1t/alethe-agents) · [官网](https://alethe-agents.kc1t.com/) · 个人维护 · 中文 README

**本地优先桌面工作区：并行运行与管理多个编码 agent 和终端**

基于 Tauri/Rust/React/xterm.js 的跨平台桌面应用，将 Claude Code、Codex、Copilot 等 agent CLI 与普通 shell 放在同一工作区并行运行：每个 agent 占据真实 PTY 的面板，拥有独立会话与历史，支持崩溃/重启后会话恢复；统一管理各 agent 共享的 CLI 安装、MCP 服务器与技能，支持对话在 agent 间交接。附带编排技能 alethe：由 lead agent 按剧本将任务分配给并行 worker，worker 只回传结果。桌面应用面向 macOS/Windows/Linux 提供下载。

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

- 多 agent 并行：每面板独立 PTY、工作目录与会话，支持恢复与交接
- MCP/Skills 统一管理面板：跨 agent 配置读取、复制与验证
- 内置编排技能：lead agent 按剧本分派 Claude/Codex 等 worker，只回传结果以节省上下文
- 插件体系：插件目录带 SHA-256 校验，安装后默认关闭并经信任对话框

## 适用场景

- 在多个仓库同时运行多个编码 agent 并保持会话不丢
- 统一管理各 agent 的 MCP 服务器与技能配置
- 让 lead agent 把重构任务分派给多个 worker 并行执行
- 通过 GitHub PR 面板在隔离 worktree 中发起 AI 代码评审

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L47: **Alethe is a desktop workspace built for that.** Every agent runs in a real PTY inside a persistent
> L97: Agents can optionally be routed through 9router, a local proxy

## 星数曲线

```mermaid
xychart-beta
    title "Kc1t/alethe-agents 星数(近 24 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 1162 --> 1273
    line [1171, 1185, 1190, 1194, 1201, 1204, 1208, 1214, 1215, 1219, 1222, 1225, 1228, 1236, 1241, 1240, 1242, 1245, 1249, 1250, 1255, 1260, 1264, 1264]
```

2026-11-10 1,171 → 2026-12-09 1,264（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `b2da49a376b2` · [字段定义](../../DATASET.md)*
