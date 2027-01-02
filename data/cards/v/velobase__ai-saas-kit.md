# velobase/ai-saas-kit

⭐ 617 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/velobase/ai-saas-kit) · 组织维护 · 中文 README

**AI 开发者的开源 SaaS 脚手架：内置计费/支付/反滥用**

Velobase Harness 是面向 AI SaaS 开发者的开源样板与应用框架，将用户账户、用量计费、积分、支付、AI 聊天、后台任务、归因、联盟推广、反滥用与管理工具打包为 MIT 许可的代码基础。技术栈为 Next.js/TypeScript/Prisma/BullMQ，Web 与 Worker 可单进程或分服务运行，数据库依赖本地 Docker 中的 PostgreSQL 与 Redis。提供中文文档，移动端 IAP、Apple 登录、自托管 OTA 更新与推送等跨平台能力内置。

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

- 用量计费、积分、订阅支付与账单面板开箱即用
- 联盟推广系统含复式记账、退款追回与 USDT 提现
- 反滥用控制：速率限制、Turnstile、一次性邮箱检查、访客配额
- 移动端 IAP 服务端校验（StoreKit 2 / Google Play Billing）与自托管 Expo OTA

## 适用场景

- 把 AI 原型加上订阅与用量计费变成付费产品
- 为 AI 应用接入归因、联盟推广与付费转化追踪
- 保护免费 AI 积分不被滥用
- 为已有 AI 应用补充生产级基础设施

## 场景标签

 · 领域:软件开发工具/SaaS 基础设施

## 证据(README 行号)

> L59: Velobase Harness is an open-source AI SaaS boilerplate and application framework
> L63: affiliate/referral systems, anti-abuse controls, admin tools, and deployment
> L66: **Category:** open-source AI SaaS framework, AI SaaS boilerplate, Next.js SaaS

## 星数曲线

```mermaid
xychart-beta
    title "velobase/ai-saas-kit 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 616 --> 618
    line [617, 617]
```

2026-12-31 617 → 2027-01-02 617（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `0da536a426dc` · [字段定义](../../DATASET.md)*
