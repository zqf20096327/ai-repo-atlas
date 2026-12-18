# im-xiangda-li/ProxmoxMCP-Plus

⭐ 703 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/im-xiangda-li/ProxmoxMCP-Plus) · [官网](https://github.com/RekklesNA/ProxmoxMCP-Plus#readme) · 个人维护

**让 LLM/AI agent 通过 MCP 与 OpenAPI 安全管理 Proxmox VE**

一个位于 AI 客户端与 Proxmox VE 之间的控制平面，通过 MCP 与 OpenAPI 两条入口暴露同一套运维能力：VM 与 LXC 生命周期、快照、备份恢复、ISO、存储与集群检查、SSH 容器命令执行及持久化异步任务跟踪。安全机制包括 API token、bearer 认证、命令策略、审批令牌、TLS 校验、工具白/黑名单过滤，以及可选的 OAuth（PKCE）浏览器授权，OAuth 状态存于 PostgreSQL。面向 homelab 与运维人员，经 PyPI 或 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 与 OpenAPI 双入口暴露同一套 Proxmox 运维操作
- 持久化任务跟踪：job_id、UPID、轮询、重试、取消与审计历史
- 安全控制：命令策略、审批令牌、TLS 校验、工具 allow/denylist 过滤
- 可选 OAuth 授权码流（PKCE），OAuth 状态持久化于 PostgreSQL

## 适用场景

- 在 Claude Desktop/Cursor 等 MCP 客户端中对话式管理 VM 与 LXC
- 用 HTTP 自动化或 no-code 工具触发备份、快照等运维流程
- 运维团队为 AI agent 执行宿主机操作加审批与策略门禁

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Operate Proxmox VE from MCP clients, AI agents, and OpenAPI tooling through one security-conscious control plane fo
> L35: - `MCP` for Claude Desktop, Cursor, VS Code, Open WebUI, Codex, and other MCP-capable agents
> L36: - `OpenAPI` for HTTP automation, dashboards, internal tools, and no-code workflows

## 星数曲线

```mermaid
xychart-beta
    title "im-xiangda-li/ProxmoxMCP-Plus 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 666 --> 706
    line [669, 672, 674, 677, 682, 683, 684, 686, 687, 689, 691, 695, 697, 699, 702, 703]
```

2026-11-27 669 → 2026-12-18 703（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `da3a88152e44` · [字段定义](../../DATASET.md)*
