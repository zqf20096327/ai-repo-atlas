# openai/tunnel-client

⭐ 741 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/openai/tunnel-client) · 组织维护

**开发者用 CLI，把私有 MCP 服务器安全接入 ChatGPT/Codex**

Go 编写的客户侧 CLI 与 SDK，是 Secure MCP Tunnel 的运行时组件：与私有或 localhost MCP 服务器同机运行，通过 OpenAI 托管的 /v1/mcp/{tunnel_id} 端点以轮询队列协议转发请求，使 ChatGPT、Codex、Responses API、AgentKit 可访问内网 MCP 服务器而无需公网入站。提供 /healthz、/readyz、/metrics 与可选 /ui 面板，支持 mTLS、TLS 最低版本控制、区域控制面选择、OAuth、请求 ID 与 W3C 追踪上下文转发；可作为 Go SDK 经内存传输嵌入进程，macOS 经 Homebrew 安装并支持 brew services 登录自启。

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

- CLI 与 Go SDK 双形态，SDK 可将 MCP 服务器嵌入同一进程（内存传输，无需绑定端口）
- 内嵌 stateless/stateful 两种演示 MCP stub，含 server_info/echo/uppercase 工具
- 运维可观测：/healthz、/readyz、/metrics 与可选 /ui dashboard
- TLS 1.3 协商与最低版本强制、区域控制面 residency 选择、mTLS 设置

## 适用场景

- 把内网 Kubernetes 集群或笔记本上的 MCP 服务器接入 ChatGPT
- 安全团队不批准新增入站防火墙规则时连接本地工具
- 用 Go SDK 在单进程中内嵌 MCP 服务器并通过隧道交付
- 本地 MCP 服务器对接 Codex 而不暴露公网端点

## 场景标签

 · 领域:AI 基础设施/MCP 连接

## 证据(README 行号)

> L3: `tunnel-client` is the customer-run agent behind Secure MCP Tunnel. It connects
> L8: This CLI and its Go SDK run beside your private MCP server.
> L18:  network and need an OpenAI-hosted product to reach it.

## 星数曲线

```mermaid
xychart-beta
    title "openai/tunnel-client 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 663 --> 748
    line [670, 671, 672, 673, 674, 678, 685, 688, 690, 695, 697, 699, 701, 705, 708, 709, 711, 713, 714, 716, 720, 724, 727, 737, 741, 741]
```

2026-12-03 670 → 2027-01-02 741（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d47c4be87ed7` · [字段定义](../../DATASET.md)*
