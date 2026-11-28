# 8enSmith/mcp-open-library

⭐ 103 · TypeScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/8enSmith/mcp-open-library) · 个人维护

**面向 AI 助手的 Open Library 图书检索 MCP 服务器**

实现 Model Context Protocol 的服务器，封装 Internet Archive 的 Open Library API，向 MCP 兼容客户端（如 Claude Desktop）暴露九个只读查询工具：按题名/作者/主题/ISBN 等检索图书与作者、获取作者详情与照片 URL、获取封面 URL、查询作品的完整记录及各版本列表。所有搜索分页返回（默认 10 条、上限 50），失败以 isError 工具结果返回供助手自行纠正。通过 npx 直接运行，也可 Docker 构建测试，运行需 Node v22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个只读查询工具覆盖图书/作者/作品/版本检索，带 readOnlyHint 注解
- 搜索结果分页（limit 默认 10、上限 50），返回 JSON 投影而非原始载荷
- 封面/照片工具先验证图片存在再返回 URL
- 支持 npx 快速启动、Claude Code 一条命令添加、MCP Registry 命名安装

## 适用场景

- 让 Claude Desktop 等助手查询图书与作者信息
- 在对话中按 ISBN 获取书籍详情与封面图
- 通过作品 key 查询某本书的全部版本信息

## 场景标签

 · 领域:AI 生态/MCP 工具

## 证据(README 行号)

> L9: A Model Context Protocol (MCP) server for the Open Library API that enables AI assistants to search for book and aut
> L17: This project implements an MCP server that provides tools for AI assistants to interact with the Open Library. It a
> L106: This server implements the Model Context Protocol, which means it can be used by any MCP-compatible AI assistant o

## 星数曲线

```mermaid
xychart-beta
    title "8enSmith/mcp-open-library 星数(近 7 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-28"]
    y-axis "stars" 98 --> 104
    line [99, 100, 99, 100, 102, 103, 103]
```

2026-10-26 99 → 2026-11-28 103（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d2fbd6b8f0f3` · [字段定义](../../DATASET.md)*
