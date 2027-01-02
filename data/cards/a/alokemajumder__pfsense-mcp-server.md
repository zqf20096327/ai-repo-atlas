# alokemajumder/pfsense-mcp-server

⭐ 134 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/alokemajumder/pfsense-mcp-server) · [官网](https://pfsensemcp.alokemajumder.com) · 个人维护

**用自然语言经 MCP 管理 pfSense 防火墙的服务器**

连接 Claude Desktop、Claude Code 或任意 MCP 客户端与 pfSense 防火墙，通过对话完成查询、诊断与配置变更。针对 pfSense REST API v2 提供 332 个经 wire-format 验证的工具，覆盖防火墙规则、NAT、VPN、DNS、DHCP、证书、日志等子系统。安全机制包括：201 个变更工具均带限流与审计日志，51 个高风险工具需 confirm=True，支持 dry_run 预览、MCP_READ_ONLY 只读模式与工具白名单。安装需 Python 3.11+，pfSense 侧需安装 REST API v2 包。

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

- 332 个工具覆盖 18 类 pfSense 子系统，对照 REST API v2.11.1 schema 做契约测试
- 9 层 guardrail：变更类工具限流、审计日志、高风险操作需 confirm=True
- 只读模式（131 个只读工具）与允许工具白名单
- 支持 Basic Auth / API Key / JWT 三种认证与 stdio / HTTP 两种传输

## 适用场景

- 在 Claude Desktop 中用对话管理 pfSense 防火墙规则与 NAT
- 运维人员用只读模式诊断流量与服务状态
- 批量封禁 IP 并保留可回滚的配置版本记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **332 tools** across every subsystem · **wire-format verified** against the pfSense REST API · **safety guardrails**
> L29: **pfSense MCP Server** connects Claude Desktop, Claude Code, and any other MCP client to your pfSense firewall. Ask
> L33: - Every change goes through a multi-layer guardrail pipeline.

## 星数曲线

```mermaid
xychart-beta
    title "alokemajumder/pfsense-mcp-server 星数(近 7 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 129 --> 135
    line [130, 131, 130, 131, 132, 134, 134]
```

2026-12-20 130 → 2027-01-02 134（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `58a8e764494f` · [字段定义](../../DATASET.md)*
