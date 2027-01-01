# agentcommunity/agent-identity-discovery

⭐ 50 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/agentcommunity/agent-identity-discovery) · [官网](https://aid.agentcommunity.org/) · 组织维护

**为 agent 服务提供基于 DNS TXT 记录的发现标准与多语言解析库**

AID 是一个开放协议与配套工具集：通过在 `_agent.<domain>` 发布 DNS TXT 记录（失败时可回退 `.well-known` JSON），声明某域名下 agent 交互入口及其所用协议（MCP、A2A、OpenAPI 等），并可用 Ed25519 HTTP 消息签名做端点证明。仓库提供 TypeScript/Python/Go/Rust/.NET/Java 多语言库（部分尚未发布包）、aid-doctor CLI 用于检查/生成记录，以及带在线解析器的 Workbench。面向需要发布或解析 agent 服务的开发者；Go/Rust/.NET/Java 包尚未发布，需从源码使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以单条 DNS TXT 记录发布 agent 发现信息，无需中央注册表
- 支持 MCP、A2A、OpenAPI、gRPC、GraphQL 等多种协议的发现
- 提供 Node/浏览器/Python/Go 等多语言发现库与 aid-doctor CLI
- v2 含基于 RFC 9421 的 Ed25519 端点证明与域名绑定指示

## 适用场景

- 为自己的域名发布 agent 服务发现记录
- 在客户端中解析任意域名的 agent 入口与协议
- 用 CLI 校验/生成 AID DNS 记录

## 场景标签

 · 领域:Agent 基础设施/协议

## 证据(README 行号)

> L27: AID is a minimal, open standard that answers one question: **"Given a domain name, where does its agent interaction
> L29: It uses a single DNS `TXT` record to make any agent service—whether it speaks MCP, A2A, or another protocol—instant
> L80: - **Protocol-Agnostic:** Discover agents speaking MCP, A2A, OpenAPI, or even local protocols running in Docker.

## 星数曲线

```mermaid
xychart-beta
    title "agentcommunity/agent-identity-discovery 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-12-03 48 → 2027-01-01 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b03d87220488` · [字段定义](../../DATASET.md)*
