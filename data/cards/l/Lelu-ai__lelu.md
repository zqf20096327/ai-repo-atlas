# Lelu-ai/lelu

⭐ 102 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**为 AI agent 提供操作前的授权网关：四类决策、人工审核与审计日志**

Go 编写的开源授权引擎，位于 agent 与真实操作之间：动作执行前调用 HTTP 接口，返回 allow/deny/human_review/compute 四种决策，全部决策写入哈希链签名的审计日志。分层管线包括提示注入筛查、置信度门控、YAML/OPA/Rego/Cedar 策略、风险模型与会话污染追踪。声明自身不做强制执行，需 agent 侧遵守决策；单进程、SQLite 存储不支持多副本。提供 TS/Python/Go SDK、MCP server 与 dashboard。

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

- 四类决策：allow / deny / human_review / compute
- 人工审核绑定具体调用，支持多审核人法定人数与常设授权
- 哈希链签名审计日志，可验证、重放并导出 SIEM
- 一次 HTTP 调用即可从任意语言或框架接入

## 适用场景

- agent 执行退款、发邮件、删记录等敏感操作前要求人工批准
- 为编码 agent 设置护栏：允许编辑测试，部署与 secrets 转人工审核
- 为 agent 动作生成可验证的合规审计证据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Authorization engine for AI agents.
> L30: **Lelu is an open-source authorization engine that sits between your AI agent and the real world.** Before the agen
> L37: It's one HTTP call from any language or framework, every decision is written to a signed, hash-chained audit log, a

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 77 --> 104
    line [79, 80, 81, 82, 85, 86, 88, 89, 90, 92, 93, 95, 97, 99, 100, 102, 101, 102, 102]
```

2026-11-20 79 → 2026-12-19 102（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bc2c6fba98d5` · [字段定义](../../DATASET.md)*
