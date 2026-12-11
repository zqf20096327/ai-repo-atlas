# openai/tunnel-client

⭐ 685 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/openai/tunnel-client) · 组织维护

**把私有/本地 MCP 服务器安全接入 ChatGPT 与 Codex 的隧道客户端**

OpenAI 官方发布的 Go CLI 与 Go SDK，作为 Secure MCP Tunnel 的客户端运行在用户的私有 MCP 服务器旁边，通过 OpenAI 托管的隧道端点以出站轮询方式把本地或内网 MCP 服务器暴露给 ChatGPT、Codex、Responses API 与 AgentKit，同时避免开放公网入站端点。提供 /healthz、/readyz、/metrics 健康探针、可选 /ui 仪表盘、内嵌演示 MCP stub、进程内 Go SDK 集成（内存 transport）、W3C trace 上下文转发与请求 ID 转发，支持 Docker/Kubernetes/VM 部署及 brew services 开机自启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 出站轮询隧道协议，私有 MCP 服务器无需公网入站端点或防火墙规则
- 可作为 Go SDK 以内存 transport 嵌入同进程 MCP 服务器
- 内嵌 stateless/stateful 演示 MCP stub，无需独立服务器即可验证
- macOS Homebrew 安装，附 brew services 开机自启与健康检查命令

## 适用场景

- 把笔记本、VM 或 Kubernetes 集群里的私有 MCP 服务器接入 ChatGPT/Codex
- 安全策略不允许为 MCP 服务器开放公网端点的企业环境
- 用 Go SDK 在同一进程中内嵌 MCP 服务器并接入 OpenAI 隧道

## 场景标签

 · 领域:LLM 基础设施/接入工具链

## 证据(README 行号)

> L3: `tunnel-client` is the customer-run agent behind Secure MCP Tunnel. It connects
> L8: This CLI and its Go SDK run beside your private MCP server.
> L72: - **Embedding an MCP server directly in a Go process?** Use the Go SDK with

## 星数曲线

```mermaid
xychart-beta
    title "openai/tunnel-client 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 628 --> 690
    line [633, 636, 637, 639, 644, 646, 647, 648, 650, 651, 652, 654, 656, 658, 661, 663, 670, 671, 672, 673, 674, 678, 685, 685]
```

2026-11-12 633 → 2026-12-11 685（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5aadc0b3e876` · [字段定义](../../DATASET.md)*
