# burgonet-eu/gateway

⭐ 12 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/burgonet-eu/gateway) · [官网](https://burgonet-eu.github.io/gateway/) · 个人维护

**企业 LLM 网关：统一入口管理模型访问与合规控制**

Rust 实现的企业级 LLM 网关，作为员工与项目访问云端模型或自托管模型的单一入口，定位为反向防火墙。功能包括哈希存储的 API token 管理、按用户/组的配额与预算限制、模型白名单、OpenAI 兼容统一 API（支持流式）、远程 MCP 服务器网关、故障回退、PII 检测与脱敏（配合 piiserver）、黑名单词过滤、OpenID Connect 单点登录、审计日志与 Prometheus 指标，内置管理与聊天 Web 界面。采用 Fair-code 许可（Commons Clause），二进制分发包运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 所有 provider 统一为一个 OpenAI 兼容 API，支持流式
- PII 检测：识别个人数据后可拦截或占位替换并在响应中还原
- MCP 网关：集中管理远程 MCP 服务器、工具权限与审批
- 配额、预算、速率限制与审计日志等治理功能

## 适用场景

- 企业统一管控员工对各 LLM provider 的访问
- 合规场景下对请求做 PII 脱敏与内容过滤
- 按用户/组设置模型用量配额与预算

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **AI enterprise gateway** implemented in Rust 🦀 that provides secure access to LLM and compliance controls for AI sy
> L7: cloud based LLM providers or self-hosted models via that single entrypoint, it can be seen as a reverse firewall.
> L14: - 🔀 **Unified API**: All the providers behind one OpenAI-compatible API, with streaming

## 星数曲线

```mermaid
xychart-beta
    title "burgonet-eu/gateway 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-23 12 → 2026-12-26 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ee823d1bc7d2` · [字段定义](../../DATASET.md)*
