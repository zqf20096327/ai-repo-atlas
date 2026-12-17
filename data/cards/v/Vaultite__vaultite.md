# Vaultite/vaultite

⭐ 281 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Vaultite/vaultite) · [官网](https://vaultite.com) · 个人维护

**本地优先的 Markdown 第二大脑，人与 AI 共同读写笔记**

Vaultite 是一个本地运行的知识库/笔记应用：以纯 Markdown 文件文件夹为数据形态，无数据库、无账号，将笔记渲染为页面与知识图谱。核心机制包括：完整编辑器（实时预览、标签页、反链、图视图、终端）、全插件化架构（文件树也以插件实现、支持热重载）、可直接沿用 Obsidian vault 及其 126 个社区插件中的 105 个，并通过 vau CLI、MCP 与 HTTP 三套统一操作接口供 Claude Code、Codex 等 agent 与 MCP 客户端读写同一 vault。提供桌面安装包、Docker 镜像与源码运行三种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Markdown 文件存储，无数据库，可用 git/iCloud 同步、其他 Markdown 应用打开
- 通过 vau CLI / MCP / HTTP 统一接口供 Claude Code、Codex 及任意 MCP 客户端访问
- 兼容 Obsidian vault（属性、链接、快捷键）并支持 105/126 已测社区插件
- 全插件化架构，热重载，可在 vault 内自行编写插件

## 适用场景

- 把现有 Obsidian 笔记库迁移为可自托管的本地知识库
- 让 Claude Code 等 agent 直接读写我的笔记 vault
- 在家庭服务器或 VPS 上自托管个人知识库，通过浏览器访问

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L4:  Own your memories. A local knowledge base you and your AI write together, in plain Markdown files.
> L20: A second brain for you and your AI: a folder of Markdown files (your vault) you both write in, which Vaultite draws
> L27: - **Made for agents.** Claude Code, Codex and any MCP client share one set of operations (the `vau` CLI, MCP, HTTP)

## 星数曲线

```mermaid
xychart-beta
    title "Vaultite/vaultite 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 13 --> 305
    line [37, 42, 61, 77, 159, 214, 231, 245, 249, 251, 252, 254, 256, 257, 258, 261, 263, 271, 273, 274, 276, 279, 281]
```

2026-11-18 37 → 2026-12-17 281（+244）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `aa7cd5dd9c58` · [字段定义](../../DATASET.md)*
