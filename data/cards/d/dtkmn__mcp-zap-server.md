# dtkmn/mcp-zap-server

⭐ 71 · Java · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/dtkmn/mcp-zap-server) · [官网](https://danieltse.org/mcp-zap-server/) · 个人维护

**给 AI 客户端提供自托管 ZAP 扫描操作的 MCP 服务器**

通过 MCP over Streamable HTTP 将 OWASP ZAP 暴露给 MCP 客户端，使 agent 可在自有基础设施上执行爬取、主动/被动扫描、API 导入、读取 findings 与报告。提供 API key/JWT 认证、工具作用域、运行时策略包、限流与审计事件等操作者控制，扫描任务经队列调度，支持内存或 PostgreSQL 存储。部署路径包括 Docker Compose、JVM 容器镜像与 Kubernetes Helm chart。声明与 ZAP 官方项目无隶属关系。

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

- 扫描工具覆盖爬取、主动/被动扫描、API 导入、findings 与报告
- 操作者控制：API key/JWT 认证、工具作用域、策略包、限流与审计事件
- 扫描队列与历史：排队启动、状态/停止控制、findings 基线与证据导出
- Docker Compose 本地部署与 Helm Kubernetes 部署

## 适用场景

- 让 AI 客户端在自有基础设施上运行引导式 Web 安全扫描
- 用队列与基线跟踪扫描任务并导出证据报告
- 在 Kubernetes 上部署带认证与审计的扫描服务

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: `mcp-zap-server` exposes ZAP through MCP over streamable HTTP so agentic tools can run operator-controlled security
> L30: - **operator control** through API-key or JWT auth, tool scopes, runtime policy bundles, rate limits, and audit eve

## 星数曲线

```mermaid
xychart-beta
    title "dtkmn/mcp-zap-server 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-29"]
    y-axis "stars" 66 --> 72
    line [67, 68, 67, 69, 70, 71, 71]
```

2026-10-27 67 → 2026-11-29 71（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c6536fc8fa8f` · [字段定义](../../DATASET.md)*
