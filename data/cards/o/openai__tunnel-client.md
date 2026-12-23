# openai/tunnel-client

⭐ 713 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/openai/tunnel-client) · 组织维护

**把私有/本地 MCP 服务器安全接入 ChatGPT 等服务的客户端**

OpenAI Secure MCP Tunnel 的客户侧代理 CLI：将私有网络或 localhost 上的 MCP 服务器连接到 ChatGPT、Codex、Responses API 与 AgentKit，流量经由 OpenAI 托管的隧道端点转发，MCP 服务器无需暴露到公网或开放入站防火墙规则。提供 Go SDK 支持在同一进程内以内存 transport 嵌入 MCP 服务器，内置 /healthz、/readyz、/metrics 探针、可选 /ui 仪表盘、嵌入式 demo 工具、请求 ID 与 W3C trace 上下文转发（后者默认关闭需 opt-in）。macOS 经 Homebrew 安装并支持 brew services 开机自启。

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

- 出站轮询/响应队列协议，MCP 服务器保持内网不暴露公网
- Go SDK 支持内存 transport 同进程嵌入 MCP 服务器
- 内置健康探针、指标与可选管理 UI，另有嵌入式 echo/uppercase demo 工具
- 支持区域控制面端点选择、mTLS、请求 ID 与 trace 上下文转发

## 适用场景

- 让 ChatGPT 或 Codex 访问内网 Kubernetes 集群里的 MCP 服务器
- 安全团队不允许开入站防火墙规则时接入私有 MCP 服务
- 在 Go 进程内直接嵌入 MCP 服务器并接入 OpenAI 隧道
- macOS 上以 brew services 常驻运行隧道客户端

## 场景标签

 · 领域:AI 基础设施/MCP 连接

## 证据(README 行号)

> L3: `tunnel-client` is the customer-run agent behind Secure MCP Tunnel. It connects
> L5: the Responses API, and AgentKit through an OpenAI-hosted MCP tunnel endpoint,
> L8: This CLI and its Go SDK run beside your private MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "openai/tunnel-client 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 646 --> 719
    line [652, 654, 656, 658, 661, 663, 670, 671, 672, 673, 674, 678, 685, 688, 690, 695, 697, 699, 701, 705, 708, 709, 711, 713]
```

2026-11-24 652 → 2026-12-23 713（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `709103c7950b` · [字段定义](../../DATASET.md)*
