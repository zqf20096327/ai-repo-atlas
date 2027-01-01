# vast-data/vast-admin-mcp

⭐ 17 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/vast-data/vast-admin-mcp) · [官网](https://pypi.org/project/vast-admin-mcp/) · 组织维护

**面向 VAST 集群管理员的 MCP 服务器：让 AI 工具执行存储监控与管理**

将 VAST 数据集群的管理操作通过 MCP 协议暴露给 AI 工具（Cursor、Claude Desktop、VS Code、Windsurf），供集群管理员与租户管理员使用。提供集群/视图/租户/配额/快照/告警/硬件的列举与监控、性能图表与数据流图；默认只读，加 --read-write 后开放视图/快照/配额/用户等创建删除工具，且所有变更调用须经 API 白名单。支持 stdio 或 HTTP 传输（bearer token 或 OAuth/OIDC 认证），凭据可经 keyring/环境变量/K8s secrets 提供，列表工具可通过 YAML 模板定制。要求 Python 3.10+ 与 jq。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 向 AI 工具暴露集群监控、管理与诊断操作
- 默认只读；--read-write 模式开放创建/删除工具并经 API 白名单限制
- stdio/HTTP 双传输，支持 bearer token、OAuth/OIDC 与 per-request 凭据
- YAML 模板驱动的动态工具扩展与 Kubernetes/Helm/systemd 部署支持

## 适用场景

- 在 IDE 中用自然语言查询 VAST 集群容量、性能与告警
- 让 AI 助手创建 NFS 视图、快照或设置配额（需 --read-write）
- 通过 HTTP/远程方式为 Kubernetes 环境部署集中管理入口

## 场景标签

 · 领域:基础设施/存储管理

## 证据(README 行号)

> L8: VAST Admin MCP exposes VAST cluster admin operations to MCP-capable AI tools (Cursor, Claude Desktop, VS Code, Winds
> L327: - **fastmcp** — MCP server framework

## 星数曲线

```mermaid
xychart-beta
    title "vast-data/vast-admin-mcp 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7b33d86deacd` · [字段定义](../../DATASET.md)*
