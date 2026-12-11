# Kc1t/alethe-agents

⭐ 1,268 · TypeScript · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/Kc1t/alethe-agents) · [官网](https://alethe-agents.kc1t.com/) · 个人维护

**本地优先桌面工作区：并行运行与编排多个编码 agent**

基于 Tauri/Rust/React 的 Windows/Linux 桌面应用，让 Claude Code、Codex、Copilot 等 CLI agent 在真实 PTY 中并排运行，各自保留会话与历史；统一管理 agent 共享的 MCP 服务器、技能与对话（支持 Claude Code 会话移交 Codex）。带插件系统（含插件目录与 SHA-256 校验）、git 面板、PR 审查，以及可选的编排板/编排技能：由 lead agent 按剧本把任务派给多个 worker。macOS 版本在独立仓库。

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

- 每个 agent 运行在真实 PTY，会话可崩溃/重启后恢复
- 统一管理各 agent 的 MCP 服务器与技能，支持会话在 agent 间移交
- 插件系统：插件目录、SHA-256 校验、信任对话框与权限声明
- 编排技能 alethe：lead agent 按剧本分派 Claude Code/Codex 等 worker

## 适用场景

- 在多个仓库同时并行运行多个编码 agent
- 跨 agent 统一查看和管理 MCP 服务器配置
- 用 lead agent 将重构任务分派给多个廉价 worker 并汇总结果

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  The multi-agent coding workspace.
> L51: **Alethe is a desktop workspace built for that.** Every agent runs in a real PTY inside a persistent
> L56: Windows-first desktop app for Windows and Linux, local-first, built with Tauri, Rust, React, and `xterm.js`.

## 星数曲线

```mermaid
xychart-beta
    title "Kc1t/alethe-agents 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1183 --> 1275
    line [1190, 1194, 1201, 1204, 1208, 1214, 1215, 1219, 1222, 1225, 1228, 1236, 1241, 1240, 1242, 1245, 1249, 1250, 1255, 1260, 1264, 1268, 1268]
```

2026-11-12 1,190 → 2026-12-11 1,268（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `36f2c312e940` · [字段定义](../../DATASET.md)*
