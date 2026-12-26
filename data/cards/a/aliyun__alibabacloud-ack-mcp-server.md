# aliyun/alibabacloud-ack-mcp-server

⭐ 122 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/aliyun/alibabacloud-ack-mcp-server) · 组织维护 · 中文 README

**让 AI 助手通过 MCP 操作阿里云 ACK 容器集群**

阿里云容器服务 MCP Server：将 ACK 集群/资源管理、Kubernetes 原生操作（kubectl 类读写）、可观测性（Prometheus 指标查询与自然语言转 PromQL、控制面 SLS 日志、审计日志）及诊断巡检能力统一为 MCP 协议工具集，供 AI 助手与三方 Agent（Claude Code、Qwen Code、Gemini CLI 等）通过自然语言调用。支持 Helm、Docker 镜像与二进制三种部署方式，提供请求级 AK 注入、读写权限控制与 Host/Origin 白名单等安全机制；当前版本未内置 MCP 级认证，生产环境需配合反向代理等手段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 ACK 资源管理、K8s 操作与可观测性统一为 MCP 标准化工具集
- 支持自然语言转 PromQL 与 SLS SQL 的集群可观测查询
- 提供 Helm/Docker/二进制三种部署方式与 stdio/SSE/HTTP 传输模式
- 内置 ACK、K8s、可观测体系最佳实践经验沉淀

## 适用场景

- 通过 AI Agent 用自然语言执行 ACK 集群诊断与巡检
- 让编码助手查询集群日志与 Prometheus 指标排查 Pod OOM 等故障
- 在企业容器运维体系中接入 AI 自动化运维工具链

## 场景标签

 · 领域:云原生/Kubernetes 运维

## 证据(README 行号)

> L8: 将 ACK 集群/资源管理、Kubernetes 原生操作与容器场景的可观测性能力、安全审计、诊断巡检等运维能力统一为 AI 原生的标准化工具集。
> L9: 本工具集的能力被阿里云容器服务智能助手功能集成。也可支持三方 AI Agent (kubectl-ai、QWen Code、Claude Code、Cursor、Gemini CLI、VS Code等)或自动化系统调用集成，基于 M

## 星数曲线

```mermaid
xychart-beta
    title "aliyun/alibabacloud-ack-mcp-server 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-22", "2026-12-26"]
    y-axis "stars" 119 --> 123
    line [121, 120, 121, 122, 122]
```

2026-11-27 121 → 2026-12-26 122（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `7e4317623d40` · [字段定义](../../DATASET.md)*
