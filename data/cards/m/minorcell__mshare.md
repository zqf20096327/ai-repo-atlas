# minorcell/mshare

⭐ 24 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/minorcell/mshare) · [官网](https://share.minorcell.dev/mshare/) · 个人维护

**把 AI agent 生成的 HTML 静态内容一键变为可分享的私有链接**

部署在用户自有 Cloudflare 账户（Workers+R2+KV）中的静态内容分享网关：通过 CLI 或管理后台将本地 HTML 文件或静态文件夹发布为带 token/密码/公开三种访问模式的链接，默认 noindex 防爬虫，支持过期时间、即时撤销、密码轮换、全资源门禁与每日清理任务。提供浏览器一键部署、手动 wrangler 部署、GitHub Actions 自动部署四种安装途径，并附带可让 coding agent 代为部署与发布的 Agent Skill。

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

- 一条命令将本地 HTML/静态文件夹发布为私有分享链接
- token/密码/公开三种访问模式，默认 noindex 且全资源受门禁保护
- 支持过期时间、即时撤销（410）、密码轮换与定时清理 R2
- 提供 Agent Skill，可由 Claude Code/Cursor 等 agent 代为部署与发布

## 适用场景

- 把 AI 生成的分析报告发布给客户，48 小时后自动失效
- 给同事临时预览前端原型，随时撤销或轮换密码
- 自托管发布公开文档页并主动允许索引

## 场景标签

 · 领域:开发者工具/静态托管与分享

## 证据(README 行号)

> L37: **`mshare` solves this in one command** — turning any local HTML file or static folder into a private, auto-expirin
> L87: ### Option 2: Let an AI Agent Deploy It for You

## 星数曲线

```mermaid
xychart-beta
    title "minorcell/mshare 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 26
    line [4, 7, 11, 20, 21, 22, 23, 24, 24]
```

2026-12-14 4 → 2027-01-01 24（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4eb989a84ff6` · [字段定义](../../DATASET.md)*
