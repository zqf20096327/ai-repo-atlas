# gensecaihq/pfsense-mcp-server

⭐ 130 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/gensecaihq/pfsense-mcp-server) · 组织维护

**用自然语言管理 pfSense 防火墙的 MCP 服务器**

将 Claude Desktop、Claude Code 等任何 MCP 客户端接入 pfSense 防火墙的 MCP 服务器：把 pfSense REST API 封装为 332 个工具，覆盖防火墙规则、NAT、VPN、DNS、DHCP、证书、接口、日志等子系统，用户以对话方式查询状态和下发配置变更。内置 9 层防护管线：变更工具限速与审计日志、51 个高风险工具需 confirm=True、支持 dry_run 预览与只读模式，变更前捕获可回滚的配置版本号。要求 pfSense 安装第三方 REST API v2 包。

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

- 332 个工具经 pfSense REST API v2.11.1 schema 的契约测试验证
- 9 层防护：高风险工具需 confirm=True、限速、审计日志、secrets 脱敏
- 支持 dry_run 预览、只读模式（131 个只读工具）与工具白名单
- 三种认证方式：Basic Auth、API Key、JWT

## 适用场景

- 通过对话创建防火墙规则、端口转发和批量封禁 IP
- 管理 OpenVPN/IPsec/WireGuard 等 VPN 配置与状态诊断
- 运维人员排查防火墙日志、连通性与系统健康
- 需要限制 AI 写权限时以只读模式接入防火墙查询

## 场景标签

`网络安全` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: **pfSense MCP Server** connects Claude Desktop, Claude Code, and any other MCP client to your pfSense firewall. Ask
> L117: 332 tools across every major pfSense subsystem:
> L39: Managing a pfSense firewall means clicking through web UI tabs, remembering field names, and hoping you don't fat-f

## 星数曲线

```mermaid
xychart-beta
    title "gensecaihq/pfsense-mcp-server 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 120 --> 131
    line [121, 122, 123, 124, 125, 126, 127, 128, 129, 130]
```

2026-11-20 121 → 2026-12-19 130（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c9e18438e155` · [字段定义](../../DATASET.md)*
