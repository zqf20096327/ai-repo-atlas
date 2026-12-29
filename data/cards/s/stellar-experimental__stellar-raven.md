# stellar-experimental/stellar-raven

⭐ 17 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/stellar-experimental/stellar-raven) · [官网](https://raven.stellar.org) · 组织维护

**为 AI agent 提供 Stellar 生态文档与数据的远程 MCP 网关**

部署在 Cloudflare Workers 上的远程 MCP 服务器，将 Stellar 生态的多类来源（Lumenloop API、Stellar Light/Scout 公开 API、官方开发者文档、stellar.org 站内搜索、SDF 官方开发者技能）聚合到统一目录，经认证后供 MCP 客户端调用。提供 search（查找服务操作与技能）和 execute（在网络隔离的 Worker 沙箱中运行 agent 编写的 JavaScript，服务调用由宿主适配器代为完成并保管密钥）两个工具。支持 OAuth（WorkOS AuthKit 登录，令牌 1 小时有效、90 天可刷新）。官方托管于 raven.stellar.org，也可用 Node 24 本地运行。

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

- search/execute 两个工具经统一目录访问 Lumenloop、Scout、官方文档等来源
- execute 在网络隔离的 Dynamic Worker 沙箱中运行 agent 编写的 JavaScript，密钥由宿主适配器持有
- 自建 OAuth 授权服务器（WorkOS AuthKit），令牌 1 小时有效、90 天刷新
- 固定引用 SDF 官方开发者技能（stellar/stellar-dev-skill）至已审阅的 commit

## 适用场景

- 让支持 MCP 的 AI agent 查询 Stellar/Soroban 官方文档与生态数据
- 为 agent 编写提供经过审阅的 Stellar 开发者技能
- 在沙箱中执行 agent 生成的 JavaScript 并代为调用生态服务 API

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: Stellar Raven is a remote MCP server on Cloudflare Workers exposing two tools over one catalog of
> L9: - `search` finds service operations and skills, and describes each source family's scope.
> L10: - `execute` runs agent-written JavaScript in a networkless Dynamic Worker isolate. Host adapters

## 星数曲线

```mermaid
xychart-beta
    title "stellar-experimental/stellar-raven 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-30 17 → 2026-12-29 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f6f81b132009` · [字段定义](../../DATASET.md)*
