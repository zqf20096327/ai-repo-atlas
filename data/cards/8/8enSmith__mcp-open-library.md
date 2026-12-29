# 8enSmith/mcp-open-library

⭐ 106 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/8enSmith/mcp-open-library) · 个人维护

**让 AI 助手查询 Open Library 图书/作者信息的 MCP 服务器**

实现 Model Context Protocol 的服务器，封装 Internet Archive 的 Open Library API，向 MCP 兼容客户端（如 Claude Desktop）暴露 9 个只读查询工具：图书检索（标题/作者/主题/ISBN 等）、作者检索与详情、封面与照片 URL、作品完整记录及版本列表。返回 JSON 投影而非原始响应，支持分页排序，所有工具带 readOnlyHint 注解，失败以 isError 结果返回。通过 npx 免构建运行，支持 MCP Registry 按名安装、Docker 测试；运行需 Node v22.23.4。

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

- 9 个只读查询工具覆盖图书、作者、作品与版本检索
- 全部工具标注 readOnlyHint/openWorldHint，只读查找
- 发布至官方 MCP Registry，可按名称安装
- 返回 JSON 投影，封面工具校验图片存在性

## 适用场景

- 在 Claude Desktop 中查询图书与作者信息
- 按 ISBN/OLID 获取书籍详情与封面图 URL
- 查询某部作品的全部版本（版本、语言、ISBN）

## 场景标签

 · 领域:AI 生态/MCP 工具服务

## 证据(README 行号)

> L10: A Model Context Protocol (MCP) server for the Internet Archive's Open Library API that enables AI assistants to sea
> L18: This project implements an MCP server that provides tools for AI assistants to interact with the Open Library. It a
> L105: This server implements the Model Context Protocol, which means it can be used by any MCP-compatible AI assistant o

## 星数曲线

```mermaid
xychart-beta
    title "8enSmith/mcp-open-library 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-13", "2026-12-28", "2026-12-29"]
    y-axis "stars" 102 --> 107
    line [103, 104, 105, 106, 106]
```

2026-11-30 103 → 2026-12-29 106（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2eb6c0a270d6` · [字段定义](../../DATASET.md)*
