# TangGee/aiopsterm

⭐ 352 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/TangGee/aiopsterm) · [官网](https://aiopsterm.com) · 个人维护 · 中文 README

**面向人类与 AI 的开源桌面运维终端，统一 SSH 与多 Agent 管理**

基于 Electron/Vue 3/TypeScript 的本地优先桌面运维终端（macOS/Windows/Linux，v0.1.5）：整合本地与远程终端标签、SSH/堡垒机连接（含 JumpServer 资产同步）、双栏 SFTP、Kubernetes 工作台与只读数据库 AI。AI 相关机制包括：内嵌 Codex CLI 经绑定终端执行只读检查与审批制命令（远程免装 agent）、集中收件箱跟踪 Codex/Claude Code/Antigravity/OpenCode/Kimi Code 会话、经 Telegram/飞书/如流网关远程控制终端，以及双向 MCP 集成。提供签名安装包与源码构建方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agentless Host Agent：内嵌 Codex CLI 经绑定终端执行审批制命令，远程服务器无需安装任何组件
- Multi-Agent Session Hub：集中跟踪 Codex/Claude Code/Antigravity/OpenCode/Kimi Code 会话并支持全文检索与文件差异审查
- IM 网关远程控制：经 Telegram/飞书/如流执行 /key、/ai、/screenshot、/auth 等命令
- 严格只读的 Database AI 与 Kubernetes 资源管理集成于同一工作台

## 适用场景

- 通过 SSH 管理多台主机与堡垒机资产，免去多个付费 SSH 客户端
- 远程排障时让内嵌 AI 读取实时输出并经审批执行修复命令
- 离开工位时经 IM 远程查看终端、导航 TUI 并完成 SSH 认证
- 在一个收件箱中集中处理多个编码 Agent 的审批与产出审查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **An open-source operations terminal built for humans and AI (macOS / Windows / Linux)**: unify SSH & bastion termin
> L28: - **Multi-tab terminal workspace** — local and remote terminals share tabs, right/down splits, drag-to-merge, scrol
> L121: aiopsterm-owned code is licensed under the Apache License 2.0. Third-party attributions are listed in NOTICE, and 

## 星数曲线

```mermaid
xychart-beta
    title "TangGee/aiopsterm 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 388
    line [13, 32, 65, 93, 153, 224, 289, 302, 305, 308, 318, 331, 336, 342, 345, 344, 345, 346, 347, 352, 354, 352, 352]
```

2026-11-20 13 → 2026-12-19 352（+339）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d3f038bdca1d` · [字段定义](../../DATASET.md)*
