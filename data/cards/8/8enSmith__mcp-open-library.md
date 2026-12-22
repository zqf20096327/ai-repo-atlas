# 8enSmith/mcp-open-library

⭐ 105 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/8enSmith/mcp-open-library) · 个人维护

**Open Library 的 MCP 服务器：让 AI 助手检索图书与作者信息**

实现 Model Context Protocol 的服务器，将 Internet Archive 的 Open Library API 封装为 9 个只读工具：按书名/作者/主题/ISBN 等检索书目、查询作者详情与照片、获取封面 URL、查询作品完整记录及版本列表，结果以 JSON 投影返回并支持分页。任何 MCP 兼容客户端（如 Claude Desktop）可接入；通过 npx 免安装运行，也可手动构建、经 MCP Registry 安装或用 Docker 测试。所有工具标注 readOnlyHint。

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

- 9 个只读 MCP 工具覆盖书目检索、作者详情、封面与版本查询
- npx 免安装启动，提供 Cursor/VS Code 一键安装按钮与 MCP Registry 发布
- 检索支持 Solr 自由查询、排序与分页（limit 上限 50）
- 工具标注 readOnlyHint/openWorldHint，错误以 isError 结果返回

## 适用场景

- 在 Claude Desktop 里自然语言查书和查作者资料
- 让 AI 助手根据 ISBN 获取书籍版本与封面信息
- 接入自建 MCP 客户端扩展图书目录检索能力

## 场景标签

 · 领域:AI 生态/MCP 工具服务

## 证据(README 行号)

> L10: A Model Context Protocol (MCP) server for the Open Library API that enables AI assistants to search for book and au
> L18: This project implements an MCP server that provides tools for AI assistants to interact with the Open Library. It a
> L105: This server implements the Model Context Protocol, which means it can be used by any MCP-compatible AI assistant o

## 星数曲线

```mermaid
xychart-beta
    title "8enSmith/mcp-open-library 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-09", "2026-12-13", "2026-12-22"]
    y-axis "stars" 102 --> 106
    line [103, 104, 105, 105]
```

2026-11-23 103 → 2026-12-22 105（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0a262a52896d` · [字段定义](../../DATASET.md)*
