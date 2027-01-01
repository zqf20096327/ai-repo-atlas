# goal-works-eng/portfolio

⭐ 9 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/goal-works-eng/portfolio) · [官网](https://portfolio.goal-works.workers.dev/) · 个人维护

**开发者作品集模板：AI 聊天助手回答访客提问，项目可在浏览器演示**

以模板形式发布的开发者个人作品集：纯 HTML/CSS/原生 JS 无构建步骤，全部内容由单一 js/data.js 驱动页面、两个聊天引擎与可打印简历。AI 聊天助手经 Cloudflare Worker 调用 Claude API，仅基于站内事实回答，API key 服务端保管并对每位访客限流；无 API key 时自动切换离线回答引擎。支持部署到 Cloudflare Workers（主）或 Netlify Functions（备用），含浏览器测试、axe-core 无障碍检查与每日在线站点巡检。MIT 许可，个人内容需自行替换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 聊天助手仅基于站内事实回答，带离线引擎回退
- 每个项目链接 /demos/ 下的可交互浏览器演示
- 一个 data.js 同时驱动页面、聊天引擎与简历
- API key 服务端保管、按访客限流、可设月度消费上限

## 适用场景

- 用 Use this template 快速搭建自己的开发者作品集
- 向访客展示可在浏览器直接操作的项目样例
- 通过编辑单一 data.js 维护站点与聊天内容

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8: A developer portfolio with an **AI chat assistant** that answers visitors' questions about your work, and a **workin
> L20: - **AI chat assistant**: answers visitors' questions using only the facts on the site (Claude API via a Cloudflare 
> L52: The site runs on **Cloudflare Workers** (static assets + `worker/index.mjs` for `/api/*`). The API handlers use sta

## 星数曲线

```mermaid
xychart-beta
    title "goal-works-eng/portfolio 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 5 --> 10
    line [6, 9, 9]
```

2026-12-28 6 → 2027-01-01 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1fd70ea81e95` · [字段定义](../../DATASET.md)*
