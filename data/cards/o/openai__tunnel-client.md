# openai/tunnel-client

⭐ 674 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/openai/tunnel-client) · 组织维护

**把私有/本地 MCP 服务器安全接入 ChatGPT/Codex 的客户端**

OpenAI 官方提供的客户侧 CLI 与 Go SDK，运行在私有 MCP（Model Context Protocol）服务器旁，通过 OpenAI 托管的隧道端点把笔记本、虚拟机或 Kubernetes 集群上的 MCP 服务器接入 ChatGPT、Codex、Responses API 与 AgentKit，无需开放入站防火墙规则或公网端点。提供 /healthz、/readyz、/metrics 与 /ui 运维端点，支持区域控制面端点选择、mTLS、OAuth、W3C 链路追踪（默认关闭）、请求 ID 转发，并可经 Homebrew 服务或 Docker/Kubernetes 部署。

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

- CLI 与 Go SDK 两种形态，SDK 支持内存传输内嵌进同一 Go 进程
- 内置 embedded MCP stub 演示工具（server_info/echo/uppercase）
- 健康检查、就绪探针、指标与本地 UI 端点
- Homebrew 安装含 shell 补全与 brew services 开机自启

## 适用场景

- 把本地或内网 MCP 服务器接入 ChatGPT/Codex 而不暴露到公网
- 企业内安全策略不允许新增入站防火墙规则时连接私有工具
- 在 Kubernetes 或虚拟机上部署受监管的 MCP 隧道运行时

## 场景标签

 · 领域:开发者工具/MCP 基础设施

## 证据(README 行号)

> L3: `tunnel-client` is the customer-run agent behind Secure MCP Tunnel. It connects
> L8: This CLI and its Go SDK run beside your private MCP server.
> L45: - **Building a compatible client in another language?** Read

## 星数曲线

```mermaid
xychart-beta
    title "openai/tunnel-client 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 590 --> 681
    line [597, 624, 628, 629, 633, 636, 637, 639, 644, 646, 647, 648, 650, 651, 652, 654, 656, 658, 661, 663, 670, 671, 672, 673, 674]
```

2026-11-07 597 → 2026-12-07 674（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `67c4c14a85e3` · [字段定义](../../DATASET.md)*
