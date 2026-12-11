# boldare/askdare

⭐ 3 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/boldare/askdare) · [官网](https://askdare.vercel.app) · 组织维护

**给网站加 AI 聊天机器人：一条路由一个脚本标签即接入**

基于 Next.js 与官方 OpenAI SDK 构建的可嵌入聊天机器人库：安装包后运行 init 即生成聊天路由、机器人配置与脚本标签，无需数据库。支持基于文档的引用式回答、自定义工具、语音输入、表单与线索收集、人工转接、管理控制台与成本仪表盘，可选用 Postgres/pgvector 与 S3/Upstash 等自托管存储。安全机制包括 CHAT_SECRET 服务器端保存、加密会话令牌、速率限制、令牌预算与 Cloudflare Turnstile。面向使用 Next.js 的网站开发者与团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 API 路由 + 一个 script 标签嵌入任意网站，无需数据库
- 基于文档的知识库回答，带引用来源，可自选 pgvector 或内置索引
- 回答评测（eval 命令）、Prompt 版本管理与 A/B 测试
- 人工转接、表单/线索收集、管理控制台与成本仪表盘

## 适用场景

- 给自己的 Next.js 网站快速加一个带知识库引用的 AI 客服
- 对聊天机器人回答质量做回归测试与版本对比
- 将访客对话转交人工客服或收集线索表单
- 在自有 Postgres/S3 中保存对话与附件数据

## 场景标签

`聊天机器人` `RAG` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L3:  An AI chatbot for any website, served by your Next.js app on the official OpenAI SDK.
> L4:  One route, one script tag, no database required.
> L28: How it works: install the package, run init, and paste one script tag on any website. The chat opens on the site fr

## 星数曲线

```mermaid
xychart-beta
    title "boldare/askdare 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `e7956cae9ef1` · [字段定义](../../DATASET.md)*
