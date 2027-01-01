# mandarwagh9/MachineAuth

⭐ 61 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/mandarwagh9/MachineAuth) · [官网](https://machineauth.vercel.app/) · 个人维护

**为 AI agent 提供 API 访问认证与权限基础设施**

以 Go 编写的认证与权限基础设施服务，参照 OAuth 2.0 客户端凭证模式为 AI agent 签发短期 RS256 JWT，替代共享长期 API key。提供 agent 的增删改查与凭证轮换、按 agent 的用量统计与审计日志、组织/团队多租户隔离、带重试与投递追踪的 webhook，以及 React 编写的管理后台。开发模式用 JSON 文件零数据库运行，生产环境可切换 PostgreSQL。附 TypeScript 与 Python SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OAuth 2.0 Client Credentials 流程与 RS256 JWT 签发，支持 RFC 7662 内省与 RFC 7009 撤销
- agent 生命周期管理与零停机凭证轮换，按 agent 记录用量与审计日志
- 组织/团队多租户隔离，JWT 声明包含 org_id/team_id
- 零数据库模式（JSON 文件存储）与 Postgres 生产配置，附管理后台与 TS/Python SDK

## 适用场景

- 为调用外部 API 的 AI agent 签发短期凭证，避免暴露长期 API key
- 按组织与团队隔离管理多个 agent 的访问范围
- 通过审计日志与用量统计追踪 agent 的 API 访问活动

## 场景标签

 · 领域:AI 基础设施/认证与权限

## 证据(README 行号)

> L29: MachineAuth provides **authentication and permission infrastructure** that allows AI agents to securely access APIs
> L31: **MachineAuth is OAuth for AI agents.**
> L35: MachineAuth solves this. We provide secure identity, permission, and access control for AI agents — allowing them t

## 星数曲线

```mermaid
xychart-beta
    title "mandarwagh9/MachineAuth 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-12-03 61 → 2027-01-01 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `92b84c6cd6ec` · [字段定义](../../DATASET.md)*
