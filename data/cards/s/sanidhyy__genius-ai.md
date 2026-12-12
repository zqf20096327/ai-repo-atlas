# sanidhyy/genius-ai

⭐ 86 · TypeScript · MIT · 推送 2026-11-19 · [GitHub](https://github.com/sanidhyy/genius-ai) · [官网](https://ai-genius.netlify.app/) · 个人维护

**基于 Next.js 的多模态 AI SaaS 平台模板**

一个 Next.js 16 SaaS 应用的开源模板，集成对话、图像生成、代码生成与音乐生成页面；采用 React、TypeScript、Tailwind CSS、Prisma 与 MySQL（Aiven 数据库），使用 Clerk 做用户认证、Stripe 处理订阅付费、Crisp 提供客服聊天，并在 Netlify/Vercel 部署。用户需自行配置 OpenAI 与 Replicate 的 API 密钥（存于加密 httpOnly cookie），通过 .env 完成十余项密钥配置后方可运行。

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

- 提供对话、图像生成、代码生成、音乐生成四类功能页面
- Clerk 认证 + Stripe 订阅付费 + Prisma/MySQL 数据层
- OpenAI 与 Replicate 用户凭据经加密 httpOnly cookie 存储
- 支持 Netlify 与 Vercel 部署

## 适用场景

- 搭建一个支持多模态 AI 生成的 SaaS 应用
- 学习 Next.js 全栈应用的组织结构
- 需要接入 Stripe 订阅与 Clerk 认证的项目参考

## 场景标签

`聊天机器人` `图像生成` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L1: # Genius - A Modern Next.js 16 SaaS AI Platform.
> L87: Generate two separate secrets with `openssl rand -hex 32` and set them as `AI_SETTINGS_COOKIE_NAME` and `VERIFICATI
> L124: React JS Next JS Typescript Tailwind CSS Netlify Prisma MySQL

## 星数曲线

```mermaid
xychart-beta
    title "sanidhyy/genius-ai 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-02", "2026-12-12"]
    y-axis "stars" 84 --> 87
    line [85, 86, 86]
```

2026-11-13 85 → 2026-12-12 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `66a238c2275b` · [字段定义](../../DATASET.md)*
