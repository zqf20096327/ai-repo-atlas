# Lelu-ai/lelu

⭐ 90 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**AI agent 动作授权引擎：每次调用前置检查并留审计**

位于 agent 与外部动作之间的开源授权引擎：agent 执行退款、发邮件、删记录等操作前调用 Lelu，返回 allow/deny/human_review/compute 四种决策，全部写入签名哈希链审计日志。管道包含提示注入过滤、置信度门控、YAML/OPA-Rego 策略评估、风险模型、人工审核队列（Slack/Teams/PagerDuty）与行为异常评分。README 明确声明其为建议层而非强制层、单进程 SQLite 存储、默认单 API key 等限制，17 项独立审计发现已关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种决策输出：allow/deny/human_review/compute，全部写入签名审计日志
- 5 层提示注入过滤与置信度门控（仅能收紧决策）
- 人工审核暂停→批准→恢复流程，支持 Slack/Teams/PagerDuty
- Claude Code 插件经 PreToolUse 钩子接入每次工具调用，默认影子模式

## 适用场景

- 给能执行删库、退款、发邮件的 agent 加人工审批关卡
- 给 Claude Code 编码 agent 配置危险命令拦截与影子模式
- 自托管记录 agent 每个决策的审计日志

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L32: **Lelu is an open-source authorization engine that sits between your AI agent and the real world.** Before the agen
> L45: Lelu sits next to your policy engine, not in place of it. OPA, Cedar, Cerbos and your identity provider decide who 
> L118: **Four outcomes. Every decision audited. No other changes to how you build.** Works with OpenAI, Anthropic, LangCh

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 66 --> 92
    line [69, 70, 68, 72, 75, 76, 77, 78, 79, 80, 81, 82, 85, 86, 88, 89, 90]
```

2026-11-01 69 → 2026-12-04 90（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a25aa061523e` · [字段定义](../../DATASET.md)*
