# sanidhyy/genius-ai

⭐ 86 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/sanidhyy/genius-ai) · [官网](https://ai-genius.netlify.app/) · 个人维护

**开发者的 Next.js SaaS 模板：对话/图像/代码/音乐生成**

基于 Next.js 16、React 19 与 Prisma/PostgreSQL 的 SaaS 平台模板，提供对话聊天、图像生成、代码生成与音乐生成页面，集成 Clerk 登录、Stripe 订阅支付、Neon 数据库与 Crisp 客服。用户在 Settings 中填入自己的 OpenAI 与 Replicate 凭据，凭据经 httpOnly cookie 加密存储；部署目标为 Netlify/Vercel。安装需 NodeJS、克隆仓库、配置十余个环境变量后 npm/pnpm 安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话、图像、代码、音乐四类生成功能页面
- Clerk 认证 + Stripe 订阅/Webhook 集成
- 用户自填 OpenAI/Replicate 凭据并以加密 httpOnly cookie 存储
- 提供截图与完整 .env 配置说明

## 适用场景

- 作为 Next.js SaaS AI 应用的起步模板
- 搭建带订阅付费的多模态生成服务
- 学习 Clerk/Stripe/Prisma 在 Next.js 中的集成方式

## 场景标签

`聊天机器人` `图像生成` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L1: # Genius - A Modern Next.js 16 SaaS AI Platform.
> L87: Generate two separate secrets with `openssl rand -hex 32` and set them as `AI_SETTINGS_COOKIE_NAME` and `VERIFICATI
> L122: ## :gear: Tech Stack

## 星数曲线

```mermaid
xychart-beta
    title "sanidhyy/genius-ai 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-25"]
    y-axis "stars" 84 --> 87
    line [85, 86, 86]
```

2026-11-26 85 → 2026-12-25 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a3c7e970babc` · [字段定义](../../DATASET.md)*
