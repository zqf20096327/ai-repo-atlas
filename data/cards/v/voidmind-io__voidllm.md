# voidmind-io/voidllm

⭐ 152 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/voidmind-io/voidllm) · [官网](https://voidllm.ai) · 组织维护

**自托管 LLM 代理网关：给需要隐私合规的团队做访问控制与用量管理**

用 Go 编写的自托管 LLM 代理与 AI 网关，部署在应用与各家 LLM 提供商之间，提供 OpenAI 兼容接口、API key 管理、org/team/user RBAC、速率与 token 预算、多部署负载均衡与故障转移、用量追踪。架构上不存储、不记录任何 prompt/响应内容，只记录元数据（调用者、模型、token 数、延迟），内置 PII 匿名化与 MCP 网关，定位为面向 GDPR 合规场景的团队私有部署。单二进制运行，数据库默认 SQLite，可选 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零知识代理架构：prompt/响应内容不落盘，仅追踪元数据
- OpenAI 兼容代理并提供 Anthropic /v1/messages 与 /v1/responses 原生转发
- MCP 网关：外部 MCP 服务器代理、访问控制与 Code Mode（WASM 沙箱 JS 编排工具调用）
- 负载均衡、自动故障转移、熔断器与健康感知路由

## 适用场景

- 为团队自托管 LLM 基础设施提供统一的访问控制与用量看板
- 因隐私或合规要求不能记录 prompt 的组织接入多家 LLM 提供商
- 多提供商环境下做模型别名、负载均衡与故障转移
- 通过 MCP 网关对内部 MCP 工具做访问控制与会话管理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **A privacy-first LLM proxy and AI gateway for teams that take control seriously.**
> L15: VoidLLM is a self-hosted LLM proxy that sits between your applications and LLM providers - OpenAI, Anthropic, Azure
> L49: Your apps speak the OpenAI API to VoidLLM. It authenticates the key, applies RBAC, rate limits and budgets, resolve

## 星数曲线

```mermaid
xychart-beta
    title "voidmind-io/voidllm 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-02", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 147 --> 153
    line [149, 150, 149, 148, 149, 150, 151, 152, 152]
```

2026-11-25 149 → 2026-12-24 152（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8e29f3bd8b57` · [字段定义](../../DATASET.md)*
