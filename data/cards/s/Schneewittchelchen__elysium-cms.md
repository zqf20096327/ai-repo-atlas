# Schneewittchelchen/elysium-cms

⭐ 5 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Schneewittchelchen/elysium-cms) · [官网](https://www.elysium-cms.com) · 个人维护 · 中文 README

**面向非开发编辑的 Headless CMS，内置 AI 辅助**

基于 TypeScript（Fastify、SQLite、Vue 3）的 Headless CMS，以单进程 Node.js 运行，无需外部数据库或云服务。为编辑者提供页面树、可视化编辑、多语言翻译、媒体库、版本管理与一键更新等功能。AI 部分可选启用：页面助手起草内容、元素填充、矢量插画生成、SEO 补全与整站翻译，所有 AI 变更以提案形式呈现并记录日志；内置 MCP 服务器提供 27 个工具供 Claude、Cursor 等代理读写内容。前端以 JSON 接口获取页面。当前为 beta 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 MCP 服务器提供 27 个工具供 AI 代理按用户权限读写内容
- AI 助手起草页面、填充元素、生成矢量插画并翻译整站，所有变更需确认且可撤销
- 页面以结构化 JSON 输出，支持 TypeScript 类型生成与静态站点生成端点
- 单进程 Node.js 运行，使用 SQLite 无需外部数据库

## 适用场景

- 为不懂开发的编辑团队搭建可视化管理的多语言网站
- 让 AI 代理通过 MCP 接口代为维护页面与翻译内容
- 自托管的内容站点，前端以 JSON API 获取页面数据

## 场景标签

 · 领域:内容管理/网站建设

## 证据(README 行号)

> L3: **A headless CMS with AI built in – for editors who are not developers, and for developers who want a simple API.**
> L13: It is built with TypeScript (Fastify, SQLite, Vue 3) and runs as a single Node.js process – no external database, n
> L23: - **Your choice of provider:** Claude Code or Codex on your server (no API key), or Anthropic, OpenAI, Google Gemin

## 星数曲线

```mermaid
xychart-beta
    title "Schneewittchelchen/elysium-cms 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-07 3 → 2026-12-18 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `fe2f6e66a261` · [字段定义](../../DATASET.md)*
