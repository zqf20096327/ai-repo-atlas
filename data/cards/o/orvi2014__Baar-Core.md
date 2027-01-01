# orvi2014/Baar-Core

⭐ 19 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/orvi2014/Baar-Core) · [官网](https://baar.robatdasorvi.com) · 个人维护

**LLM Agent 的本地预算熔断与模型路由库**

以 Python 库形式提供的 LLM Agent 运行前治理层：每次调用前在本地估算成本，预算不足时抛出 BudgetExhausted，请求不发出网络连接。机制包括语义路由（由轻量模型评估任务复杂度选择大小模型）、预算不足时自动降级、工具调用守卫（@baar_guard 限制调用次数与扣费）、循环检测（按工具返回结果判定重复并给模型提示）以及多租户/按用户配额（SQLite 持久化）。提供 LangChain/LangGraph 集成、MCP server 和 OpenAI 兼容 HTTP 端点。面向生产环境部署自主 Agent、需要按用户配额的 SaaS 团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地预检成本估算，超预算请求零网络调用
- 语义路由 + 预算感知降级（大/小模型切换）
- LoopDetector 按返回内容识别三类循环模式并提示模型改道
- LangChain/LangGraph 集成、MCP server 与 OpenAI 兼容 HTTP 服务

## 适用场景

- 给生产环境的自主 Agent 设置硬性花费上限
- SaaS 按用户分配 $0.10 级别的 LLM 配额并跨重启持久化
- 阻止 Agent 工具调用死循环浪费预算
- 为 Claude Code/Cursor 提供 MCP 预算门控工具

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Pre-flight runtime governance for LLM agents. Enforces hard execution limits locally — before requests reach the pro
> L61: 1. **Pre-flight check** — Estimates cost locally before any network call. Kills the request if it would overshoot.
> L116: `BaarMiddleware` wraps any compiled LangGraph graph and enforces hard limits at the outer loop level — before a si

## 星数曲线

```mermaid
xychart-beta
    title "orvi2014/Baar-Core 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-14", "2027-01-01"]
    y-axis "stars" 18 --> 21
    line [20, 19, 19]
```

2026-12-03 20 → 2027-01-01 19（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a030bd510cc4` · [字段定义](../../DATASET.md)*
