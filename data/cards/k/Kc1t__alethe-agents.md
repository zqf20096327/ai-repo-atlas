# Kc1t/alethe-agents

⭐ 1,274 · TypeScript · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/Kc1t/alethe-agents) · [官网](https://alethe-agents.kc1t.com/) · 个人维护

**多编码 agent 的本地桌面工作区：并行运行、组织与会话恢复**

基于 Tauri/Rust/React/xterm.js 的 Windows 与 Linux 桌面应用（macOS 为独立仓库），把 Claude Code、Codex、Copilot 等多个编码 agent CLI 与 shell 放在同一工作区并行运行。每个 agent 运行在真实 PTY 中，具备独立会话与历史、持久化布局、崩溃后恢复会话、MCP 服务器统一管理与跨 agent 会话交接等机制；插件目录以 SHA-256 校验安装、默认关闭并经信任对话框启用。Orchestration 技能支持 lead agent 分派工作给多个 worker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多个 agent CLI 与 shell 在真实 PTY 中并行运行，支持会话恢复
- MCP 服务器跨 agent 统一管理、验证与复制，写入原子提交
- Claude Code 对话可经本地脱敏 context packet 交接给 Codex
- Orchestration 编排：playbook 画布、worker 卡片报告状态/成本/token

## 适用场景

- 同时管理跨多个仓库的多个编码 agent 会话
- 统一管理机器上各 agent 共享的 MCP 服务器与技能
- 用 lead agent 编排多个 worker 并行完成重构任务
- 通过 LAN 网页视图在手机上跟进并回应 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L51: **Alethe is a desktop workspace built for that.** Every agent runs in a real PTY inside a persistent
> L103: Agents can optionally be routed through 9router, a local proxy
> L189: - **Orchestration board**: a lead agent delegates units of work to Claude and Codex workers that

## 星数曲线

```mermaid
xychart-beta
    title "Kc1t/alethe-agents 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1187 --> 1278
    line [1194, 1201, 1204, 1208, 1214, 1215, 1219, 1222, 1225, 1228, 1236, 1241, 1240, 1242, 1245, 1249, 1250, 1255, 1260, 1264, 1268, 1271]
```

2026-11-13 1,194 → 2026-12-12 1,271（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `7e5d2076e390` · [字段定义](../../DATASET.md)*
