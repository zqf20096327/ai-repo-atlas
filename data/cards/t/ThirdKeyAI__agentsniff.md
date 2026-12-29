# ThirdKeyAI/agentsniff

⭐ 15 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ThirdKeyAI/agentsniff) · [官网](https://docs.agentsniff.org) · 组织维护

**Rust 网络扫描器：发现网络中的 AI agent 基础设施**

AgentSniff 是一个用 Rust 编写的网络扫描工具，通过主动探测、被动监听、协议检测与行为分析发现网络中的 AI agent 基础设施。内置 9 类检测器（DNS 监控、端口扫描、MCP/A2A 探测、TLS 指纹、流量分析、SSE 检测等），将各检测器信号关联为按 IP、端口、传输层键控的服务资产，独立报告存在置信度、身份保证与安全风险。提供 CLI、带认证的 Web 仪表盘、SARIF 导出、nginx/Envoy/Traefik/Caddy 前向认证的入站 agent 拦截网关，以及通过 MCP 端点暴露的 AgentPin 凭证验证工具。支持 SQLite/PostgreSQL 持久化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 类检测器（DNS/端口/MCP/A2A/TLS 指纹/流量/SSE 等）关联为确定性服务资产
- AgentPin 与 A2A 凭证的 fail-closed 签名验证（ES256/JWS，须配合带外信任包）
- agentsniff gate 以 forward-auth 方式按用户代理、行为评分与 tripwire 拦截入站 AI agent
- 检测签名集经 ECDSA P-256 签名验证后原子更新

## 适用场景

- 扫描内网发现运行 MCP/A2A/推理服务的 agent 资产及其变更
- 在反向代理层识别并拦截或质询访问站点的爬取型 AI agent
- 以 MCP 工具形式向外部提供 AgentPin 凭证验证服务
- 通过 SARIF 导出纳入安全工作流

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: AgentSniff is a Rust network scanner for discovering AI-agent infrastructure through active probing, passive monitor
> L12: |Detector|Method|Passive privileges|Typical confidence|
> L129: `agentsniff gate` blocks AI agents coming *in* to a site. It runs as a forward-auth endpoint for nginx `auth_reque

## 星数曲线

```mermaid
xychart-beta
    title "ThirdKeyAI/agentsniff 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [16, 15, 15]
```

2026-11-30 16 → 2026-12-29 15（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bed7553d5dd9` · [字段定义](../../DATASET.md)*
