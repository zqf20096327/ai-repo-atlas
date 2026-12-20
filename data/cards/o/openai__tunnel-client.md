# openai/tunnel-client

⭐ 708 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/openai/tunnel-client)

**将私有/本地 MCP 服务器经隧道安全接入 ChatGPT 等平台的客户端**

OpenAI 提供的 Secure MCP Tunnel 客户端，以 CLI 与 Go SDK 形式运行在用户的私有 MCP 服务器旁，通过 OpenAI 托管的隧道端点把内网或 localhost 的 MCP 服务器接入 ChatGPT、Codex、Responses API 与 AgentKit，无需开放入站防火墙规则。提供 /healthz、/readyz、/metrics、可选 /ui 仪表盘、区域控制面选择、请求 ID 与 W3C trace 上下文转发（默认关闭）、内嵌演示 MCP stub 及 macOS brew services 守护方式。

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

- CLI 与 Go SDK 双形态，SDK 可与 MCP 服务器同进程内嵌运行
- 内嵌 stateless/stateful 演示 MCP stub（echo、uppercase 等工具）
- 健康探针、指标与可选管理 UI，支持区域数据驻留端点
- macOS 通过 Homebrew 安装，支持 brew services 开机自启

## 适用场景

- 把笔记本、VM 或 Kubernetes 里的私有 MCP 服务器接入 ChatGPT/Codex
- 安全策略不允许公网端点时向 OpenAI 产品暴露 MCP 工具
- 以 Go 进程内嵌方式部署 MCP 服务器而不绑定端口

## 场景标签



## 证据(README 行号)

> L3: `tunnel-client` is the customer-run agent behind Secure MCP Tunnel. It connects
> L5: the Responses API, and AgentKit through an OpenAI-hosted MCP tunnel endpoint,
> L8: This CLI and its Go SDK run beside your private MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "openai/tunnel-client 星数(近 23 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 645 --> 713
    line [650, 651, 652, 654, 656, 658, 661, 663, 670, 671, 672, 673, 674, 678, 685, 688, 690, 695, 697, 699, 701, 705, 708]
```

2026-11-21 650 → 2026-12-20 708（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3931d3b10de5` · [字段定义](../../DATASET.md)*
