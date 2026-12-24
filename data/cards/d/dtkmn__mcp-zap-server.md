# dtkmn/mcp-zap-server

⭐ 72 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/dtkmn/mcp-zap-server) · [官网](https://danieltse.org/mcp-zap-server/) · 个人维护

**给 AI 客户端自托管 ZAP 网络安全扫描的 MCP 服务器**

通过 MCP over Streamable HTTP 将自托管基础设施上的 OWASP ZAP 暴露给 AI 客户端，提供爬取、主动/被动扫描、API 导入、findings 读取、HTML 报告生成与扫描历史等工具。支持 API key 与可选 JWT 认证、运行时策略包、扫描队列（SQLite/PostgreSQL）、速率限制与审计日志。部署路径为 Docker Compose、JVM 容器镜像与 Helm/Kubernetes；需 Docker 20.10+ 与支持 Streamable HTTP 的 MCP 客户端。开源核心为 Apache-2.0，企业能力以独立扩展形式存在。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 工具覆盖爬取、主动/被动扫描、findings、报告与扫描历史
- API key 默认认证与可选 JWT 模式，附速率限制与审计事件
- SQLite 本地或 PostgreSQL 共享队列，支持多副本 worker 与 Helm 部署
- 运行时策略包支持 dry-run 与 enforcement 模式

## 适用场景

- 在自己基础设施上让 AI 客户端对授权站点执行引导式安全扫描
- 团队共享扫描队列并留存 findings 与报告历史
- 在生产环境中以限流与工具授权约束 agent 的扫描操作

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Use your AI client to crawl a site, scan it with ZAP and read the findings and reports on your own infrastructure.
> L14: `mcp-zap-server` exposes ZAP through MCP over streamable HTTP so agentic tools can run operator-controlled security

## 星数曲线

```mermaid
xychart-beta
    title "dtkmn/mcp-zap-server 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 70 --> 73
    line [71, 72, 71, 72, 72]
```

2026-11-25 71 → 2026-12-24 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e4be99c4c488` · [字段定义](../../DATASET.md)*
