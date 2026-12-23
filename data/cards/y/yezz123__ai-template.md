# yezz123/ai-template

⭐ 258 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yezz123/ai-template) · 个人维护

**多租户 SaaS 脚手架：FastAPI+Next.js，AI 为可选模块**

基于 FastAPI + authx + Next.js 的多租户 SaaS 起步模板，包含租户前端、管理门户与 FastAPI 后端，核心覆盖组织/工作区数据隔离、角色映射 authx scopes、按组织的 JWT 与 API key、邮箱邀请等。所有可选模块（OAuth、邮件、Stripe 计费、AI 聊天、Logfire、审计日志、限流）通过 FEATURE_* 环境变量开关，禁用时零运行时开销。提供 Docker Compose 与本地开发两种启动方式，含健康检查与迁移流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 组织/工作空间行级 org_id 数据隔离与 JWT org 切换
- 全部可选功能由 FEATURE_* 环境变量门控，禁用零开销
- 可选 Pydantic AI + LLM Gateway 模块（聊天、agent 模板与评测）
- Docker 一键启动含 Nginx 网关、Mailpit、健康检查端点

## 适用场景

- 周末内搭建一个带组织隔离与计费的多租户 SaaS 原型
- 按需开启 AI 聊天/计费/OAuth 等模块构建产品底座
- 以 FastAPI+Next.js 技术栈快速启动前后端+管理端项目

## 场景标签

 · 领域:Web 开发/SaaS 模板

## 证据(README 行号)

> L3: > Multi-tenant SaaS boilerplate built on FastAPI + authx + Next.js. Every feature toggleable via env vars; ship a pr
> L24: - Optional, all gated by `FEATURE_*` env vars: OAuth (Google/GitHub), magic-link, real email delivery (Resend/Seque
> L142: |`FEATURE_AI_CHAT`|`false`|Pydantic AI + LLM Gateway|

## 星数曲线

```mermaid
xychart-beta
    title "yezz123/ai-template 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-17", "2026-12-20", "2026-12-23"]
    y-axis "stars" 256 --> 260
    line [259, 258, 257, 258, 258]
```

2026-11-24 259 → 2026-12-23 258（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `30aaacbdb820` · [字段定义](../../DATASET.md)*
