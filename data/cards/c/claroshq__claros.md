# claroshq/claros

⭐ 52 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/claroshq/claros) · [官网](https://claros.org) · 组织维护

**自托管的 SaaS 生命周期邮件引擎，AI 起草人工审批**

开源的生命周期邮件引擎，面向 SaaS 团队管理用户留存邮件。核心机制：用自然语言描述流程，由 LLM 一次性编译为确定性执行计划，再由确定性引擎执行；AI 生成的邮件默认进入审批工作区，人工批准前不发送。支持 Docker+Postgres 或 Cloudflare Workers+D1 两种部署，提供 API 与 MCP 服务器，一个实例可服务多个产品，MIT 许可。发送走用户自己的 Resend/SMTP 账户，AI 调用走用户自己的 OpenAI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言流程编译为确定性执行计划，AI 不触碰定时、定向与发送路径
- AI 草稿队列等待人工审批，支持修改指令与重写草稿
- 邮件走用户的 Resend/SMTP 账户，AI 接用户自己的 OpenAI 兼容端点
- 4x4 生命周期留存网格与 7 状态联系人状态机

## 适用场景

- 为新用户引导、试用到期、支付失败等场景搭建留存邮件流
- 审批工作区中逐条审核、编辑或驳回 AI 起草的邮件
- 通过 MCP 从 Claude Code/Claude Desktop 中查看和审批待发邮件
- 自托管部署并使用自有发送通道与 LLM 密钥

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5: An AI-native alternative to Customer.io, Loops, and Mautic. Flows are written in plain language, compiled once by an
> L14: **Flows are prompts, compiled once.** There is no drag-and-drop builder. You describe the flow ("welcome them, nudg
> L20: **Everything AI-written waits for a human.** Generated emails queue in an approval workspace. You approve, reject o

## 星数曲线

```mermaid
xychart-beta
    title "claroshq/claros 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-22", "2026-12-28", "2026-12-31"]
    y-axis "stars" 48 --> 53
    line [49, 50, 51, 52, 52]
```

2026-12-02 49 → 2026-12-31 52（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cb5e0e8ba452` · [字段定义](../../DATASET.md)*
