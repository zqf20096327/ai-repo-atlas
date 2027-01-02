# ashlrai/spool

⭐ 118 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ashlrai/spool) · [官网](https://spoolsf.com) · 个人维护

**编排多个编码 agent 与算力的本地工厂调度工具**

Spool 将用户已有的编码 agent、模型订阅与本地/远程计算机统一到一个调度循环中：Balancer 按订阅配额剩余与重置时间分配任务，Router 根据历史结果学习任务与模型的匹配，Proof 机制要求改动通过可复现的测试才被接受，Inbox/leader 汇总需人工决策的事项。提供 CLI 与桌面应用，结果以补丁或分支形式等待用户确认合并。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Balancer 按 plan 配额剩余与重置时间排序分配任务
- Proof 机制：改动需通过没有它就失败的测试才被接受
- 支持接入 Claude Code、Codex、Devin 等内置 worker 与 Ollama、LM Studio、vLLM 本地模型
- CLI 管道输出 JSON，可通过 Telegram/Slack/Discord/邮件跟进

## 适用场景

- 把闲置的订阅配额调度到自己的开源项目上
- 夜间无人值守地运行经过测试验证的改动循环
- 在多台本地/SSH 计算机间分配编码任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8: into one. It hands out the work to the agents, models and computers you already have,
> L76: |Balancer|Gives a job first to the plan that would lose its rest soon, and to a model of your own when no plan is l
> L277: |Models at home|Ollama, and anything that speaks the OpenAI protocol, such as LM Studio or vLLM|

## 星数曲线

```mermaid
xychart-beta
    title "ashlrai/spool 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 129
    line [8, 22, 89, 118, 118]
```

2026-12-28 8 → 2027-01-02 118（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3669d8f1c657` · [字段定义](../../DATASET.md)*
