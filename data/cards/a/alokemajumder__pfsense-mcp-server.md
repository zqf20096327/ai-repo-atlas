# alokemajumder/pfsense-mcp-server

⭐ 131 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/alokemajumder/pfsense-mcp-server) · [官网](https://pfsensemcp.alokemajumder.com) · 个人维护

**用自然语言管理 pfSense 防火墙的 MCP 服务器**

将 Claude Desktop、Claude Code 等 MCP 客户端连接到 pfSense 防火墙，用户通过对话查询状态、诊断问题并修改配置，服务器负责调用 pfSense REST API v2。提供 332 个经线格式契约测试验证的工具，覆盖防火墙规则、NAT、VPN、DNS、DHCP、证书、服务等子系统。安全机制包括 9 层护栏管线、高风险操作需 confirm=True、速率限制、审计日志与密钥脱敏，支持只读模式与工具白名单。需 pfSense 安装 REST API v2 包，Python 3.11+ 运行。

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

- 332 个工具覆盖 17 个 pfSense 子系统，经 pfSense REST API v2.11.1 契约测试验证
- 9 层护栏：破坏性操作需显式确认、速率限制、审计日志、密钥脱敏
- 支持只读模式（131 个只读工具）、dry_run 预览与工具白名单
- 高风险变更前记录配置修订号以便回滚

## 适用场景

- 通过对话查看防火墙日志、诊断连通性与 VPN 问题
- 用自然语言批量封禁 IP 或创建端口转发
- 以只读模式让 AI 巡检防火墙状态而不允许改动

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L28: **pfSense MCP Server** connects Claude Desktop, Claude Code, and any other MCP client to your pfSense firewall. Ask
> L5: **332 tools** across every subsystem · **wire-format verified** against the pfSense REST API · **safety guardrails**
> L125: 332 tools across every major pfSense subsystem:

## 星数曲线

```mermaid
xychart-beta
    title "alokemajumder/pfsense-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 129 --> 132
    line [130, 131]
```

2026-12-20 130 → 2026-12-22 131（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7813b21fe5ee` · [字段定义](../../DATASET.md)*
