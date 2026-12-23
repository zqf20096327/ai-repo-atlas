# KevinChu1110/driftnet

⭐ 27 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/KevinChu1110/driftnet) · [官网](https://kevinchu1110.github.io/driftnet/) · 个人维护 · 中文 README

**把群聊里分享的链接抓取、摘要并归档为本地可搜索知识库**

driftnet 是一个本地优先的链接收集与整理工具：用户在群聊（LINE/Slack/Discord/Telegram）、浏览器、命令行或通过 agent 丢入链接，工具追踪到链接真正指向的项目，生成用户语言的一句话摘要并按用户文件夹结构归档，存入本地 SQLite 目录，支持全文检索（含中文）。不配置模型时链接仍保存为未分类状态，agent 可经 MCP 读取并改写笔记。要求 Node.js 22.13+，支持 npx 单命令、源码、Docker 运行，并有桌面应用与 PWA 形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多入口抓取：Chrome 扩展、聊天机器人、PWA Share Target、CLI、HTTP 调用
- 本地 SQLite 目录与全文搜索（含中文），数据留在本机，可导出 Markdown/Obsidian/Notion
- MCP 提供 15 个工具，agent 可读写同一目录；兼容 Claude Code 插件、Gemini CLI 扩展
- 任意模型或无模型均可运行；来源声誉学习与 prompt injection 防护

## 适用场景

- 把群里随手转发的文章和仓库沉淀成可搜索的本地收藏夹
- 团队/家庭群聊用机器人自动归档每日分享的链接
- 让 Claude Code 等 agent 通过 MCP 检索和保存共享链接记忆

## 场景标签

`聊天机器人` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L24: **driftnet is the net you leave in that current.** Drop links in a group chat (LINE, Slack, Discord,
> L164: - 🧩 **Any model or none, and it stays yours.** A free local model through Ollama, a Claude or Gemini subscription 
> L47: Your browser opens **http://localhost:8787** (*localhost* means "this machine"; nobody else can see it). Go to **⚙ 

## 星数曲线

```mermaid
xychart-beta
    title "KevinChu1110/driftnet 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-24 27 → 2026-12-23 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `571d760e9cb0` · [字段定义](../../DATASET.md)*
