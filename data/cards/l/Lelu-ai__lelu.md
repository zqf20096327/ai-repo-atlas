# Lelu-ai/lelu

⭐ 92 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**AI agent 的开源授权引擎：动作前检查、人审与审计**

位于 AI agent 与外部动作之间的授权引擎，对每个动作（退款、发邮件、删记录等）返回 allow/deny/human_review/compute 四种决策之一，并通过签名、哈希链的审计日志记录每条决策。决策管线包含提示注入筛查、置信度门控、YAML/Rego/CEL 策略、风险模型与会话污染跟踪，人工审批支持多审核人法定人数与standing grants。引擎以 HTTP API 或 MCP 代理形式接入，自身不强制执行决策，需 agent 侧组件遵守；单进程，状态存于 SQLite。MIT 许可，可自托管，另有托管版。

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

- 四种决策结果：allow/deny/human_review/compute
- 签名哈希链审计日志，支持回放、导出与 SIEM 流送
- 人工审批绑定到具体调用，支持多审核人法定人数
- 分层管线：注入筛查、置信度门控、YAML/Rego/CEL 策略、风险模型

## 适用场景

- 为 agent 的敏感动作（退款、部署、删除）加入人工审批环节
- 为 Claude Code 等编码 agent 设置编辑放行、安装推送需审核的护栏
- 留存可验证的决策审计记录用于合规与 SIEM 导出

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L29: **Lelu is an open-source authorization engine that sits between your AI agent and the real world.** Before the agen
> L36: It's one HTTP call from any language or framework, every decision is written to a signed, hash-chained audit log, a

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 66 --> 94
    line [70, 68, 72, 75, 76, 77, 78, 79, 80, 81, 82, 85, 86, 88, 89, 90, 92]
```

2026-11-02 70 → 2026-12-05 92（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `15ab2ae40d9e` · [字段定义](../../DATASET.md)*
