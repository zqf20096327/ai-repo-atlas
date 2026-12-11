# boffti/stardash

⭐ 37 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/boffti/stardash) · [官网](https://stardash.dev) · 个人维护 · 中文 README

**面向开发者组织和发现 GitHub 星标仓库的 AI 工作台**

StarDash 是一个运行在本地的 GitHub 星标管理工具：支持按名称、描述、笔记、标签和集合搜索星标，设置仓库状态，与 GitHub Lists 双向同步；一次 AI 处理可为最多 500 个星标生成 5-12 个集合和 15-25 个标签并归档。Radar 每晚从 GitHub 搜索、Hacker News 和关注者的星标拉取候选仓库，按用户星标画像排序并给出匹配理由。内置 MCP 服务器提供 7 个工具供 Claude Code、Cursor 等 MCP 客户端操作。单容器部署，数据存于一个 SQLite 文件；AI 功能为可选，需配置 provider 才能使用分类、Intel、Discover 等功能。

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

- AI 一次处理为星标生成集合与标签并自动归档，可复用已有分类
- Radar 每晚拉取候选仓库并按用户星标画像排序，每行显示匹配理由
- 内置 MCP 服务器，提供 7 个工具供任意 MCP 客户端调用
- 单容器单 SQLite 文件本地运行，支持 amd64 和 arm64

## 适用场景

- 整理几百个以上无处检索的 GitHub 星标仓库
- 每晚接收与自己兴趣匹配的新仓库推荐
- 通过 MCP 客户端用自然语言搜索和整理星标
- 从已星标仓库中发现适合首次贡献的 issue

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L51: > AI is optional. Search, status, notes, Radar and browsing the Contribute issue list work without a key. Generatin
> L36: **Your agent can use it.** StarDash ships an MCP server. Claude Code, Cursor or any MCP client can search your star

## 星数曲线

```mermaid
xychart-beta
    title "boffti/stardash 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-23", "2026-11-26", "2026-12-11"]
    y-axis "stars" 32 --> 38
    line [33, 34, 36, 37, 37]
```

2026-11-12 33 → 2026-12-11 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `499764e6a920` · [字段定义](../../DATASET.md)*
