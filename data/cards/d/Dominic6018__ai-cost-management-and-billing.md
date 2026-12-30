# Dominic6018/ai-cost-management-and-billing

⭐ 13 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Dominic6018/ai-cost-management-and-billing) · [官网](https://ai-cost-management-and-billing.vercel.app) · 个人维护

**AI 成本追踪与用量计费平台：记录每次 API 调用成本并向客户计费**

自托管的开源平台：应用在每次 AI 请求后上报用量，平台按各提供商公布费率计算成本并留档，仪表盘按客户、功能、agent 维度展示支出；支持月度预算与 80%/100% 阈值的邮件/Slack/webhook 告警，agent 可在执行前询问余额并超支前停止；按套餐与加价生成账单，可在 Stripe 起草发票；只读取用量数据，不接触用户对话内容。部署到 Vercel 或自有服务器，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按客户/功能/agent 维度追踪每次 AI 请求成本，保留历史费率记录
- 月度预算与 80%/100% 阈值告警，agent 执行前可查询预算
- 按套餐加价向客户计费并起草 Stripe 发票
- 自托管部署，只上报 token 用量不读取对话内容

## 适用场景

- 软件公司为 AI 功能按客户计费并核算毛利
- 代理商为客户运行 AI agent 时按项目控制预算
- 企业内部按团队分摊共享 AI 预算并提前预警

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **AI Cost Intelligence & Usage-Based Billing Platform**
> L16: - **Keeps spending under control.** Set monthly budgets and get an email, Slack or webhook alert at 80% and 100%. A
> L46: 2. **MeterVanta works out the cost.** It prices every request with the AI provider's published rates, and keeps a d

## 星数曲线

```mermaid
xychart-beta
    title "Dominic6018/ai-cost-management-and-billing 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-06", "2026-12-10", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cd2b1c12c8a0` · [字段定义](../../DATASET.md)*
