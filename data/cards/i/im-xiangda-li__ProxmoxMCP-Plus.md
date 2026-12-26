# im-xiangda-li/ProxmoxMCP-Plus

⭐ 713 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/im-xiangda-li/ProxmoxMCP-Plus) · [官网](https://github.com/RekklesNA/ProxmoxMCP-Plus#readme) · 个人维护

**让 AI 客户端经 MCP/OpenAPI 安全操作 Proxmox VE 虚拟机与容器**

面向 Proxmox VE 运维者的 MCP 服务器与 OpenAPI 桥接层：通过统一入口暴露 VM/LXC 生命周期、快照、备份恢复、ISO、存储与集群巡检、SSH 容器命令等工具，供 Claude Desktop、Cursor、VS Code、Codex、Open WebUI 等 MCP 客户端及 HTTP 自动化调用。安全机制包括 API token、bearer 认证、命令策略、审批令牌、TLS 校验与工具暴露过滤；长任务提供 job_id/UPID 跟踪与审计。提供 PyPI 安装与 Docker 部署，OAuth 模式依赖 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 与 OpenAPI 双入口覆盖同一套 Proxmox 运维工具面
- 审批门、命令策略、API token 与 TLS 校验的执行防护
- 持久化任务跟踪：job_id、UPID、轮询、取消与审计历史
- 可选 Code Mode：沙箱内脚本调用工具，带内存/调用数/时限限制

## 适用场景

- 在 Claude Desktop 中用自然语言管理虚拟机、快照和备份
- 通过 HTTP API 把 Proxmox 操作接入内部面板或无代码流程
- 对异步 Proxmox 任务做轮询、重试与审计追踪

## 场景标签

 · 领域:基础设施运维/虚拟化管理

## 证据(README 行号)

> L5:  Operate Proxmox VE from MCP clients, AI agents, and OpenAPI tooling through one security-conscious control plane fo
> L35: - `MCP` for Claude Desktop, Cursor, VS Code, Open WebUI, Codex, and other MCP-capable agents

## 星数曲线

```mermaid
xychart-beta
    title "im-xiangda-li/ProxmoxMCP-Plus 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 665 --> 717
    line [669, 672, 674, 677, 682, 683, 684, 686, 687, 689, 691, 695, 697, 699, 702, 703, 705, 707, 708, 711, 713, 713]
```

2026-11-27 669 → 2026-12-26 713（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f83c88e39554` · [字段定义](../../DATASET.md)*
