# dtkmn/mcp-zap-server

⭐ 72 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/dtkmn/mcp-zap-server) · [官网](https://danieltse.org/mcp-zap-server/) · 个人维护

**自托管 MCP 服务器：让 AI 客户端安全驱动 ZAP 网站扫描**

通过 MCP over Streamable HTTP 暴露 OWASP ZAP，使 AI 客户端能在自有基础设施上执行操作员控制的安全扫描工作流：爬取、主动/被动扫描、读取发现结果与报告。提供扫描队列与历史（PostgreSQL 存储）、API key/JWT 认证、运行时策略包、限流与配额等运营护栏。部署路径包括源码构建、Docker Compose、JVM 容器镜像与 Helm/Kubernetes。v0.20.0 起强制要求 PostgreSQL，升级前需迁移数据。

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

- 通过 MCP 暴露 ZAP 爬取、主动/被动扫描、发现结果与报告工具
- PostgreSQL 扫描队列与历史，支持多副本部署
- API key 默认认证、可选 JWT，运行时策略包支持 dry-run 与强制模式
- 限流、配额、工具范围授权、审计事件等运营护栏

## 适用场景

- 让 Codex/Claude Code 等 AI 客户端在自托管环境执行引导式网站安全扫描
- 在自己基础设施上读取扫描发现与报告而不开放不安全的扫描器访问
- 对授权目标应用执行认证爬取并生成 HTML 报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: `mcp-zap-server` exposes ZAP through MCP over streamable HTTP so agentic tools can run operator-controlled security
> L161: - **Scan tools** for crawling, active and passive scanning, API imports, findings, reports and scan history.

## 星数曲线

```mermaid
xychart-beta
    title "dtkmn/mcp-zap-server 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-20", "2026-12-21", "2026-12-23", "2027-01-02"]
    y-axis "stars" 70 --> 73
    line [71, 72, 71, 72, 72]
```

2026-12-04 71 → 2027-01-02 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3209d5f6e515` · [字段定义](../../DATASET.md)*
