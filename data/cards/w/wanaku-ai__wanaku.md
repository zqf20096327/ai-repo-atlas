# wanaku-ai/wanaku

⭐ 139 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/wanaku-ai/wanaku) · [官网](https://wanaku.ai) · 组织维护

**面向 AI Agent 的受治理动作代理：拦截并管控 MCP 工具调用**

Wanaku 是部署在 Agent 与其操作的系统之间的代理层，拦截 MCP 工具调用、Agent 间消息（A2A）与推理流量；Agent 通过它调用工具，不直接访问后端系统。治理机制包括 LLM 评估器与 WASM 脚本组成的策略执行、基于 oauth2-proxy 与 Keycloak 的身份认证与授权、按团队/租户/环境的命名空间隔离，以及审计要求。上游 MCP 服务器的工具可自动发现，Apache Camel 路由可发布为工具；提供 Web 管理界面与 CLI。安装支持一键脚本、容器镜像、systemd 与 Kubernetes/OpenShift 部署；v0.2.0 之前的 Java 版本已弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理层拦截 MCP 工具调用、A2A 消息与推理流量
- LLM 评估器 + WASM 脚本在代理层分类、过滤、阻断工具调用
- oauth2-proxy 与 Keycloak 实现认证授权，工具自动发现
- 多架构容器镜像，支持 Kubernetes/OpenShift 与 systemd 部署

## 适用场景

- 让 Agent 安全调用企业内部系统而不暴露后端
- 按团队或租户隔离管理 MCP 工具与资源
- 对 Agent 的工具调用执行策略、审计与访问控制
- 将 Apache Camel 集成路由发布为 Agent 可调用的工具

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Wanaku is a governed action proxy for AI agents. It sits between agents and the systems they act on, intercepting
> L10: Model Context Protocol (MCP) tool calls, agent-to-agent messages, and inference
> L17: systems directly. The proxy enforces policy, identity, data controls, and audit requirements.

## 星数曲线

```mermaid
xychart-beta
    title "wanaku-ai/wanaku 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-17"]
    y-axis "stars" 136 --> 140
    line [137, 139, 139]
```

2026-11-18 137 → 2026-12-17 139（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fc1d8220eaed` · [字段定义](../../DATASET.md)*
