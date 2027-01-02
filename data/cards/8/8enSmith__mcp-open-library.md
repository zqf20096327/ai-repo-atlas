# 8enSmith/mcp-open-library

⭐ 108 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/8enSmith/mcp-open-library) · 个人维护

**为 AI 助手接入 Open Library 图书/作者检索的 MCP 服务器**

实现 Model Context Protocol 的服务器，为 AI 助手提供与 Internet Archive 的 Open Library API 交互的工具：按标题、作者、主题等字段检索书目，搜索扫描书全文，获取作品详情与版本列表，按 ISBN 等标识符查书，查询作者信息与照片/封面 URL。所有工具为只读查询，返回 JSON 投影，搜索结果分页（默认 10 条、上限 50）。通过 npx 运行，无需构建，也可源码克隆后以 Node.js 20+ 运行。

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

- 10 个只读工具：书目检索、全文搜索、作品/版本/作者信息与封面/照片 URL 获取
- 结果分页（limit 默认 10 最大 50，offset 上限 1000）
- 工具带 readOnlyHint/openWorldHint 注解，错误以 isError 工具结果返回
- 发布到官方 MCP Registry，支持 Cursor/VS Code 一键安装与 Claude Code 配置

## 适用场景

- 让 Claude Desktop 等 MCP 客户端检索图书与作者信息
- 在对话中按引文片段搜索扫描书的全文
- 按 ISBN/OLID 等标识符获取书目完整记录与版本列表

## 场景标签

 · 领域:AI 工具集成/图书数据检索

## 证据(README 行号)

> L10: A Model Context Protocol (MCP) server for the Internet Archive's Open Library API that enables AI assistants to sea
> L18: This project implements an MCP server that provides tools for AI assistants to interact with the Open Library. It a
> L106: This server implements the Model Context Protocol, which means it can be used by any MCP-compatible AI assistant o

## 星数曲线

```mermaid
xychart-beta
    title "8enSmith/mcp-open-library 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-13", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 102 --> 108
    line [103, 104, 105, 106, 107, 107]
```

2026-12-04 103 → 2027-01-02 107（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `c8a9b37da08b` · [字段定义](../../DATASET.md)*
