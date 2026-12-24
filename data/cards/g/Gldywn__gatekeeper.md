# Gldywn/gatekeeper

⭐ 11 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Gldywn/gatekeeper) · [官网](https://www.trygatekeeper.dev) · 个人维护

**AI agent 的数据库护栏：审批后才执行查询**

Gatekeeper 是面向 AI agent 的数据库 harness，以 Beekeeper Studio 插件加 MCP 服务器的形式运行：agent 经 MCP 提出查询，Gatekeeper 对其分类并按已武装的模式检查，经用户批准或 Auto mode 判定后，在 Studio 已持有的连接上执行，凭据不暴露给 agent。默认只读，写操作需用户解锁对应模式并逐条批准；Auto mode 仅支持 PostgreSQL 上的受限单条 SELECT，本地四项检查加外部 evaluator 打分，全部决策记录进可导出的审计日志。需 Beekeeper Studio 5.4+ 与 Node 22+，在 macOS 上开发测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 查询审批卡片：展示请求者、涉及表、原始 SQL、敏感标记与决策
- Auto mode 自动放行合规读，写操作始终等待人工批准
- agent 不持有数据库凭据，查询走 Studio 已有连接
- 审计日志记录每条决策，可导出 Markdown/CSV/JSON

## 适用场景

- 让 Claude Code 等 agent 查询生产库时拦截危险写操作
- 团队共享数据库但不想把凭据交给 agent
- 需要对 agent 发起的每条 SQL 留存审计记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: Gatekeeper is a database harness for AI agents. A coding harness like Claude Code checks the commands an agent runs
> L16: An agent proposes a query over MCP. Gatekeeper classifies it and checks it against the mode you armed. The query ru

## 星数曲线

```mermaid
xychart-beta
    title "Gldywn/gatekeeper 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-19", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-17 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fcb9b518aebc` · [字段定义](../../DATASET.md)*
