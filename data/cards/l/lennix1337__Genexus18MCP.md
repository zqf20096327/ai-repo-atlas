# lennix1337/Genexus18MCP

⭐ 50 · C# · MIT · 推送 2026-12-17 · [GitHub](https://github.com/lennix1337/Genexus18MCP) · [官网](https://www.npmjs.com/package/genexus-mcp) · 个人维护

**让 Claude/Cursor 等 AI 客户端读写 GeneXus 知识库的 MCP 服务器**

一个 MCP 服务器，向 Claude Desktop、Claude Code、Cursor、Antigravity 等 MCP 客户端暴露 60 个工具（默认 standard 配置 20 个），用于在 GeneXus Knowledge Base 中查找对象、读取源码与规则、执行编辑、建索引、运行 GXtest、做影响分析与重构。通过原生 GeneXus SDK 支持 GeneXus 16/17/18/Evolution 3，旧版本走 reflection/COM 适配器。仅限 Windows，需本地已装 GeneXus 与 Node.js 22+，npx 一条命令完成安装并自动注册已检测到的 AI 客户端。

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

- 60 个工具覆盖浏览、编辑、数据建模、构建测试、重构与版本管理
- 原生 GeneXus SDK 支持 16/17/18/Evolution 3，旧版走 reflection/COM 驱动
- npx 安装器自动检测并注册多个 MCP 客户端，支持 --pin 固定版本
- 提供企业固定路径安装脚本以绕过 ASR/Defender 对 npx 缓存路径的限制

## 适用场景

- 用自然语言查询知识库中的交易对象、规则与调用关系
- 在聊天中让 AI 为交易添加校验规则或重构过程
- 从对话中触发构建、reorg 与 GXtest 并把错误回传给 agent
- 跨知识库重命名、提取过程并评估变更影响面

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **The problem:** AI assistants can't see or change a GeneXus Knowledge Base, so every question about your KB and ev
> L24: **GeneXus MCP Server** lets AI agents — Claude Desktop, Claude Code, Cursor, Antigravity, and any MCP-compatible cl
> L37: A quick map of what the agent can do against your real KB through the **60 tools** (details in Tool Surface; new in

## 星数曲线

```mermaid
xychart-beta
    title "lennix1337/Genexus18MCP 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-19"]
    y-axis "stars" 45 --> 51
    line [46, 47, 48, 49, 50, 50]
```

2026-11-20 46 → 2026-12-19 50（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `08b69a845c0c` · [字段定义](../../DATASET.md)*
