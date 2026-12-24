# mandarwagh9/MachineAuth

⭐ 61 · Go · MIT · 推送 2026-12-14 · [GitHub](https://github.com/mandarwagh9/MachineAuth) · [官网](https://machineauth.vercel.app/) · 个人维护

**为 AI agent 提供访问 API 的认证与权限基础设施**

MachineAuth 是面向 AI agent 的认证与权限基础设施，提供 OAuth 2.0 Client Credentials 流程、RS256 JWT 签发、令牌内省/撤销/刷新、JWKS 公钥发现等机器间认证能力。围绕 agent 提供全生命周期管理：CRUD、凭据轮换、细粒度 scope、使用量跟踪与自服务端点；支持组织/团队多租户隔离、机构级 API key、带重试与投递跟踪的 webhook。附 React 管理面板，默认 JSON 文件存储免数据库，生产可切换 PostgreSQL，另提供 TypeScript 与 Python SDK。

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

- OAuth 2.0 Client Credentials 与 RS256 JWT 令牌签发、内省、撤销、刷新
- agent 全生命周期管理：凭据轮换、scope 控制、使用量跟踪、自服务端点
- 组织/团队多租户隔离与机构级 API key 管理
- 内置 webhook 通知系统与 React 管理面板

## 适用场景

- 为调外部 API 的 AI agent 签发短期令牌替代长期 API key
- 按组织/团队隔离管理大量 agent 的权限与凭据
- 通过 webhook 跟踪 agent 的令牌与账号事件
- 在管理面板查看 agent 使用统计与审计日志

## 场景标签

 · 领域:AI 基础设施/认证授权

## 证据(README 行号)

> L29: MachineAuth provides **authentication and permission infrastructure** that allows AI agents to securely access APIs
> L35: MachineAuth solves this. We provide secure identity, permission, and access control for AI agents — allowing them t
> L70: - **OAuth 2.0 Client Credentials** — Industry-standard M2M authentication flow

## 星数曲线

```mermaid
xychart-beta
    title "mandarwagh9/MachineAuth 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-11-25 61 → 2026-12-24 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b48bdec1df5e` · [字段定义](../../DATASET.md)*
