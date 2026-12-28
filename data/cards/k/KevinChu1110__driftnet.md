# KevinChu1110/driftnet

⭐ 27 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/KevinChu1110/driftnet) · [官网](https://driftnetapp.com/) · 个人维护 · 中文 README

**个人/群聊链接收藏夹：保存聊天链接并摘要、归档、可搜索**

driftnet 是一个本地优先的链接知识库/书签管理器：从 LINE、Slack、Discord、Telegram 机器人、Chrome 扩展、命令行或 HTTP 接口收链接，接入模型时可追踪链接指向的项目、生成一句话摘要并建议文件夹；不接模型时仍保存链接到未分类目录。数据存本地 SQLite，通过 MCP、OpenAPI、llms.txt、RSS 等方式让 agent 读写同一目录。提供 npx 一条命令运行、桌面应用、Docker 与源码部署；iPhone 应用为独立产品，含免费额度与付费同步计划。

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

- 多入口收链：聊天机器人、Chrome 扩展、PWA 分享、CLI、HTTP
- 可接入模型或完全不接模型，链接仍会保存
- 本地 SQLite 存储，无账号、无服务器
- 提供 MCP server、OpenAPI、webhook 供 agent 读写目录

## 适用场景

- 把群聊里分享的 AI/技术链接集中保存成可搜索的卡片
- 无模型环境下先囤链接，之后让 agent 补摘要
- 让本地或远程 agent 通过 MCP 查询和写入书签目录
- 从 Pocket/Omnivore/Raindrop 迁移旧书签

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L31: bookmarks or the command line into one catalogue on your computer. With a model connected, it can
> L175: - 🧩 **Any model or none, and it stays yours.** A free local model through Ollama, a Claude or Gemini subscription 

## 星数曲线

```mermaid
xychart-beta
    title "KevinChu1110/driftnet 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-29 27 → 2026-12-28 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a59c376ab48d` · [字段定义](../../DATASET.md)*
