# tangredtea/Spring-Blog

⭐ 251 · Java · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/tangredtea/Spring-Blog) · 个人维护 · 中文 README

**Spring Boot 个人博客系统，可选集成 AI 内容辅助功能**

基于 Spring Boot 2.7 + MyBatis + Redis + Thymeleaf 的个人博客系统，提供 Markdown 编辑器、草稿、分类标签、评论、留言板与管理后台统计。AI 部分为可选功能：通过 OpenAI Chat Completions API 生成文章摘要、推荐标签、文章质量评分与关键词搜索，未配置 API key 时回退默认行为不报错。支持 Docker Compose 一键部署（含 MySQL/Redis），默认绑定 localhost，公开暴露前需移除演示账号。标注为适合学习/毕设/二次开发的全栈实战项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可选 AI 功能：自动摘要、标签推荐、质量评分、关键词搜索
- 未配置 AI_API_KEY 时优雅回退，无报错
- Docker Compose 部署，主机无需安装 Maven/JDK，含健康检查端点
- Redis 缓存、BCrypt 加密、SQL 注入防护、企业微信 webhook 异常通知

## 适用场景

- 搭建个人博客并用 AI 自动生成摘要与标签
- 作为 Spring Boot 全栈学习或毕业设计项目
- 二次开发定制自己的博客功能

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: > A personal blog system built with Spring Boot + MyBatis, featuring AI-powered content assistance, Redis caching, a
> L14: ### AI Integration
> L151: When AI is not configured, the system gracefully falls back to default behavior (no errors).

## 星数曲线

```mermaid
xychart-beta
    title "tangredtea/Spring-Blog 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-09", "2026-12-17", "2026-12-23"]
    y-axis "stars" 247 --> 252
    line [248, 249, 250, 251, 251]
```

2026-11-24 248 → 2026-12-23 251（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c7353e33f833` · [字段定义](../../DATASET.md)*
