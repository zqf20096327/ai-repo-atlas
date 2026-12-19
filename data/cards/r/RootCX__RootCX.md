# RootCX/RootCX

⭐ 49 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/RootCX/RootCX) · [官网](https://rootcx.com) · 组织维护

**面向企业的内部应用与 AI Agent 托管服务器**

RootCX 是一个面向企业场景的应用服务器：用自有编码工具构建业务应用与 AI Agent 后部署到该服务器，由服务器托管应用、运行 Agent，并提供共享基础设施。权限机制上，Agent 以某人身份行动且不超过其权限，权限可细化到记录级，数据变更写入审计日志；Core 服务提供 PostgreSQL 数据表、OIDC 单点登录、Agent 工具审批策略与速率限制、后台任务与 MCP 工具集成。代码保存在 Git，可自托管（Docker，需 OIDC 身份提供方）或使用 RootCX Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 权限继承所代表用户的权限，行级安全与字段级权限控制数据访问
- Agent 工具调用支持审批策略与速率限制，变更记录审计日志
- 从 manifest.json 生成 PostgreSQL 表与集合 API，React/TypeScript 应用脚手架
- CLI 构建/部署流程，Core 的 MCP server 暴露工作区上下文与数据操作

## 适用场景

- 企业内部自托管业务应用并纳入统一权限与审计治理
- 以员工身份运行 AI Agent，限制其只能执行本人权限内的操作
- 为编码 Agent 安装 RootCX 技能进行应用开发与部署

## 场景标签

 · 领域:企业应用基础设施/AI Agent 平台

## 证据(README 行号)

> L14: RootCX is an application server designed for enterprise use. Build your business
> L18: The server hosts your business applications, runs your agents, and provides shared
> L99: Agent tool calls must satisfy the agent's permissions and the authority delegated

## 星数曲线

```mermaid
xychart-beta
    title "RootCX/RootCX 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-12", "2026-12-19"]
    y-axis "stars" 48 --> 51
    line [50, 49, 49]
```

2026-11-20 50 → 2026-12-19 49（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a5adb6f42c5f` · [字段定义](../../DATASET.md)*
