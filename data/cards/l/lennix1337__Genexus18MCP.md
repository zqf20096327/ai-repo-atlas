# lennix1337/Genexus18MCP

⭐ 50 · C# · MIT · 推送 2026-12-05 · [GitHub](https://github.com/lennix1337/Genexus18MCP) · [官网](https://www.npmjs.com/package/genexus-mcp) · 个人维护

**让 AI 客户端读写 GeneXus 知识库的 MCP 服务器**

面向 Claude Desktop、Claude Code、Cursor 等 MCP 兼容客户端的 GeneXus MCP 服务器，提供 60 个工具（新装默认 20 个 standard 档），覆盖对象浏览、源码/规则读取、事务与数据模型编辑、构建/reorg/GXtest 执行、跨 KB 重命名与影响分析、XPZ 导出与 GXserver 同步。在 GeneXus 16/17/18/Evolution 3 上走原生 SDK，旧版本经 reflection/COM 驱动提供基础兼容。仅支持 Windows，Node.js 22+，通过 npx 安装并自动注册检测到的客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 个工具覆盖读取、编辑、构建、测试、重构与版本管理
- GeneXus 16–18 原生 SDK 支持，旧版本走 reflection/COM 驱动
- init 安装器自动检测并注册多个 MCP 客户端
- 提供面向企业 ASR/Defender 策略的固定路径 PowerShell 安装器

## 适用场景

- 在聊天中查询和修改 GeneXus 知识库对象
- 让 AI 助手执行构建、reorg 和 GXtest 并回读错误
- 跨 KB 重命名、提取过程前评估影响范围

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **The problem:** AI assistants can't see or change a GeneXus Knowledge Base, so every question about your KB and ev
> L24: **GeneXus MCP Server** lets AI agents — Claude Desktop, Claude Code, Cursor, Antigravity, and any MCP-compatible cl

## 星数曲线

```mermaid
xychart-beta
    title "lennix1337/Genexus18MCP 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-06"]
    y-axis "stars" 38 --> 51
    line [39, 42, 43, 45, 46, 47, 48, 49, 50, 50]
```

2026-11-06 39 → 2026-12-06 50（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `81291bb7e2a0` · [字段定义](../../DATASET.md)*
