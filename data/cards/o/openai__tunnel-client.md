# openai/tunnel-client

⭐ 701 · Go · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/openai/tunnel-client) · 组织维护

**将私有/本地 MCP 服务器安全接入 ChatGPT 等的客户端**

由客户在本地运行的 CLI 与 Go SDK，位于私有或 localhost MCP 服务器旁，通过 OpenAI 托管的 MCP 隧道端点将请求转发给 ChatGPT、Codex、Responses API 与 AgentKit，MCP 服务器无需暴露公网入口。提供 /healthz、/readyz、/metrics、可选 /ui 仪表盘、区域控制面端点选择、mTLS、OAuth、W3C trace 上下文转发与请求 ID 转发；支持内嵌演示 stub 与进程内 Go SDK 集成。macOS 经 Homebrew 安装，Docker/Kubernetes/VM 部署见文档。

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

- 出站隧道连接私有/localhost MCP 服务器与 ChatGPT、Codex、Responses API、AgentKit
- 提供 Go SDK 支持进程内嵌入 MCP 服务器（内存传输）
- 运维可观测：/healthz、/readyz、/metrics、可选 /ui 仪表盘
- 内置 cloudflared 伴生组件与 brew services 登录启动

## 适用场景

- 把笔记本、VM 或 Kubernetes 集群上的 MCP 服务器接入 OpenAI 托管产品
- 安全团队不允许开放入站防火墙规则时暴露 MCP 工具
- 在 Go 进程内直接嵌入 MCP 服务器而不绑定端口

## 场景标签

 · 领域:开发者工具/MCP 基础设施

## 证据(README 行号)

> L3: `tunnel-client` is the customer-run agent behind Secure MCP Tunnel. It connects
> L5: the Responses API, and AgentKit through an OpenAI-hosted MCP tunnel endpoint,
> L8: This CLI and its Go SDK run beside your private MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "openai/tunnel-client 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 642 --> 706
    line [647, 648, 650, 651, 652, 654, 656, 658, 661, 663, 670, 671, 672, 673, 674, 678, 685, 688, 690, 695, 697, 699, 701]
```

2026-11-19 647 → 2026-12-18 701（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a665b05e59d4` · [字段定义](../../DATASET.md)*
