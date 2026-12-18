# buildlucid/cms

⭐ 24 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/buildlucid/cms) · 组织维护

**面向团队开发者的 TypeScript 无头 CMS，管理结构化内容**

TypeScript 优先的无头 CMS，以代码定义集合与字段进行内容建模，提供编辑工作流（版本、审批、定时发布、本地化）、媒体管理和类型化 API。运行时可选 Node.js 或 Cloudflare Workers，数据库支持 PostgreSQL/LibSQL/SQLite，通过 20+ 官方插件扩展存储、邮件、认证、队列与搜索。当前处于 alpha 阶段，API 可能破坏性变更；AI 图像生成、alt 文本生成等功能需 Lucid 订阅且随 beta 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 代码定义集合、可复用 bricks、自定义字段与本地化
- 支持 Node.js 与 Cloudflare Workers 双运行时及多种数据库适配器
- 20+ 官方插件覆盖 S3/R2 存储、Resend/Nodemailer 邮件、Redis KV 等
- 默认开启匿名遥测，可通过配置或环境变量关闭

## 适用场景

- 为 Astro 等前端框架搭建无头内容后台
- 需要多角色审批与定时发布的编辑团队
- 在 Cloudflare Workers 边缘环境部署内容平台

## 场景标签

 · 领域:Web/内容管理

## 证据(README 行号)

> L11: Lucid CMS is a TypeScript-first headless CMS for teams that need flexible content modeling, polished editorial work
> L23: - **Use AI where it helps:** generate and edit images, generate alt text, and track AI usage.

## 星数曲线

```mermaid
xychart-beta
    title "buildlucid/cms 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-16 24 → 2026-12-18 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6641c20b1958` · [字段定义](../../DATASET.md)*
