# ravitemer/mcp-hub

⭐ 534 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ravitemer/mcp-hub) · [官网](https://www.npmjs.com/package/mcp-hub) · 个人维护

**MCP 服务器集中管理器：统一启停、监控与接入**

运行在 127.0.0.1 的本地协调器，管理多个本地 stdio 与远程 streamable-http/SSE MCP 服务器，并提供两类分离接口：管理 REST/SSE API（启停/刷新服务器、调用工具、查询市场、流式事件日志）与统一 MCP 端点 /mcp 及 --stdio 桥，将多服务器能力以命名空间聚合，供 Claude Desktop、Cursor、VS Code 等客户端单次连接。支持 OAuth 2.1+PKCE、本地角色分离令牌、多配置文件合并与工具过滤。要求 Node.js ≥22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合多 MCP 服务器能力到单一命名空间连接（/mcp 与 --stdio 桥）
- 本地环回认证：角色分离 0600 令牌、OAuth 2.1+PKCE、自动密钥脱敏
- 市场注册表提供服务器目录搜索与分类过滤
- 多配置文件合并、热重载与工作区自动关停

## 适用场景

- 让 Claude Desktop/Cursor 等客户端只连一次即可访问所有 MCP 服务器
- 集中启停和监控本地与远程 MCP 服务器进程
- 按团队需求对大型工具集做服务端允许/禁止列表过滤
- 通过 NixOS/Home Manager 声明式部署 mcp-hub

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A lightweight, security-hardened coordinator for Model Context Protocol (MCP) servers and clients**
> L14: MCP Hub runs a single local coordinator (`127.0.0.1`) that manages multiple local (`stdio`) and remote (`streamable
> L17: 2. **Unified MCP Server Endpoint (`/mcp` & `--stdio` bridge)** — Aggregates capabilities from all connected servers

## 星数曲线

```mermaid
xychart-beta
    title "ravitemer/mcp-hub 星数(近 8 点)"
    x-axis ["2026-10-18", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 520 --> 535
    line [521, 531, 530, 531, 532, 533, 534, 534]
```

2026-10-18 521 → 2027-01-01 534（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fbe244b31b3b` · [字段定义](../../DATASET.md)*
