# dtkmn/mcp-zap-server

⭐ 72 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dtkmn/mcp-zap-server) · [官网](https://danieltse.org/mcp-zap-server/) · 个人维护

**自托管 MCP 服务器：让 AI 客户端操作 ZAP 进行引导式 Web 安全扫描**

通过 MCP over Streamable HTTP 将 OWASP ZAP 暴露给 AI 客户端，使 agentic 工具能在自有基础设施上运行操作者受控的安全工作流：爬取、主动/被动扫描、读取发现结果与报告。内置扫描队列、API key/JWT 认证、运行时策略包、速率限制与审计事件等运营护栏；支持 Docker Compose、JVM 容器镜像与 Helm/Kubernetes 部署，多副本经 PostgreSQL 共享队列。声明为独立实现，与 ZAP 项目无隶属关系。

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

- 扫描工具覆盖爬取、主动/被动扫描、API 导入、发现结果与报告
- 扫描队列与历史由 PostgreSQL 存储，支持多副本
- API key 默认认证、可选 JWT，带运行时策略包与工具范围授权
- 提供本地 Docker Compose、OCI 镜像与 Helm/Kubernetes 部署路径

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端对授权站点执行爬取与扫描并读取报告
- 在自己服务器上托管扫描基础设施，避免把扫描器直接暴露给 agent
- 通过 Helm 在 Kubernetes 中部署可持久化的扫描队列与报告历史

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: `mcp-zap-server` exposes ZAP through MCP over streamable HTTP so agentic tools can run operator-controlled security
> L147: Docker Compose remains the easiest installation path because the MCP server is designed to operate with a ZAP side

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a0b2ffac7023` · [字段定义](../../DATASET.md)*
