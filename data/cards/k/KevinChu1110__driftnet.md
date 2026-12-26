# KevinChu1110/driftnet

⭐ 27 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/KevinChu1110/driftnet) · [官网](https://kevinchu1110.github.io/driftnet/) · 个人维护 · 中文 README

**个人本地链接笔记库：聊天/浏览器链接自动摘要归类可检索**

driftnet 是运行在自己电脑上的链接收藏与整理工具：从 Chrome 扩展、命令行或 Discord/Telegram/Slack/LINE 机器人收集链接，生成带图片、一句话摘要与建议文件夹的卡片，支持思维导图与语义检索。接入模型时可追踪帖子指向的项目并自动归类，无模型时仍保存链接待整理。数据存于本地 SQLite，通过 MCP、OpenAPI、RSS 与 webhook 供 agent 读写。需 Node.js 22.19+，桌面应用可免终端运行；iPhone 应用为独立的独立产品，不与本机版本同步。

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

- 多入口收链：Chrome 扩展、聊天机器人、命令行、HTTP 调用
- 任意模型或无模型均可运行，页面截为约 350 token 大纲后再送模型
- MCP server、OpenAPI、RSS 与 webhook 供 agent 读写同一目录
- 本地 SQLite 存储，界面与机器人回复支持 6 种语言

## 适用场景

- 把群里分享的 AI/技术链接自动整理成可检索的卡片
- 让 AI agent 通过 MCP 查询和写入我的链接目录
- 用思维导图管理收藏的文件夹分类

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L30: **driftnet is the tech notebook I built for myself.** It brings links from chats, the browser, old
> L31: bookmarks or the command line into one catalogue on your computer. With a model connected, it can
> L175: - 🧩 **Any model or none, and it stays yours.** A free local model through Ollama, a Claude or Gemini subscription 

## 星数曲线

```mermaid
xychart-beta
    title "KevinChu1110/driftnet 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-27 27 → 2026-12-26 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `56029030dc96` · [字段定义](../../DATASET.md)*
