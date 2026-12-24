# sanidhyy/lovable-clone

⭐ 27 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/sanidhyy/lovable-clone) · [官网](https://clone-vibe.vercel.app) · 个人维护

**开发者自部署的开源 Lovable 克隆：对话生成应用**

基于 Next.js 16 构建的 AI 应用生成器项目，用户通过与 AI 聊天创建应用和网站。架构上使用 Clerk 做认证与订阅、Neon PostgreSQL 加 Prisma 做数据层、E2B 提供代码执行沙箱（需本机安装 Docker Desktop 并构建沙箱模板）、Inngest agent-kit 做智能体编排、Ngrok 用于本地隧道。部署目标为 Vercel。安装依赖较多：需配置多个第三方服务账号与 API 密钥，通过 pnpm/npm 安装依赖后以 dev 模式运行。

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

- 对话式生成应用与网站，实时查看 Demo 与代码
- E2B 沙箱执行生成的代码（需自建沙箱模板）
- Clerk 认证与订阅集成，Inngest agent-kit 智能体编排
- 完整的 .env 配置文档与 Vercel 部署路径

## 适用场景

- 自托管一个对话式应用生成器供内部使用
- 学习 Next.js + E2B + Inngest 的 AI 生成应用架构
- 基于此代码库定制自己的 AI 建站工具

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L1: # AI-powered application builder built with Next.js 16
> L111: 13. Now app is fully configured 👍 and you can start using this app using either one of `pnpm run dev` or `npm run 

## 星数曲线

```mermaid
xychart-beta
    title "sanidhyy/lovable-clone 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-16", "2026-12-24"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-25 25 → 2026-12-24 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9cd9451017cc` · [字段定义](../../DATASET.md)*
