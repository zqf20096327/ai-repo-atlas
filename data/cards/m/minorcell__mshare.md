# minorcell/mshare

⭐ 21 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/minorcell/mshare) · [官网](https://share.minorcell.dev/mshare/) · 个人维护

**在自己的 Cloudflare 账户上私密分享 HTML 报告与原型**

将本地 HTML 文件或静态文件夹一键部署为带访问控制的自托管链接，运行在用户自己的 Cloudflare 免费层账户（Workers + R2 + KV）。支持 token/password/public 三种访问模式，默认 noindex、自动过期（可自定义 TTL）、可随时吊销或轮换密码，每日定时任务清理过期对象与孤儿 R2 文件。提供 CLI、Agent Skill 与内置管理门户三种使用方式，需要 Node.js 20+ 与已登录的 Wrangler CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- token/password/public 三种访问模式，默认 noindex、自动过期
- 完整运行在用户自己的 Cloudflare 账户（Workers + R2 + KV），免费层可用
- 提供 Agent Skill（npx skills add）供编码代理代为部署与发布
- 吊销返回 410、子资源全阻断，支持 Turnstile 与速率限制

## 适用场景

- 给客户发带密码、几天后自动过期的原型演示链接
- 私下分享 AI 生成的分析报告，避免公开 URL 被搜索引擎收录
- 临时给团队预览静态站点，随后一键吊销或轮换访问凭据

## 场景标签

 · 领域:开发者工具/静态文件托管

## 证据(README 行号)

> L38: **`mshare` solves this in one command** — turning any local HTML file or static folder into a private, auto-expirin
> L70: ### Option 1: Let an AI Agent Deploy It for You (Recommended)
> L114: ### 2. AI Agent Skill

## 星数曲线

```mermaid
xychart-beta
    title "minorcell/mshare 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 3 --> 22
    line [4, 7, 11, 20, 21]
```

2026-12-14 4 → 2026-12-20 21（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `40a976f9a3e3` · [字段定义](../../DATASET.md)*
