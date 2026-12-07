# 1wps67/Reducio-rag

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/1wps67/Reducio-rag) · 个人维护 · 中文 README

**本地可溯源知识库系统：给 Agent 提供带页码证据的检索**

运行在本机或内网服务器的知识库系统：将 Word/PPT/Excel/PDF/扫描件等 17 种格式解析为统一文档树与切片，通过五栏双向对照看板做解析质检（完整度低于 95% 标记待复核）。检索层基于本地 SQLite 与 BGE-M3 8-bit ONNX 实现纯 CPU 三模态混合检索，无需 Elasticsearch 或向量数据库；内置 stdio MCP Server（单工具 reducio_search）供本地 AI Agent 调用，输出精确到页码与表格行号的证据，并基于分裂共形预测做无依据拒答。macOS/Linux/Windows 提供一键启动脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 种格式高保真解析与五栏双向血缘对照质检（>=95% 完整度门控）
- 纯 CPU 三模态混合检索（BM25F + BGE-M3 稠密/稀疏），零外部数据库依赖
- 内置 stdio MCP Server 与 SKILL.md 技能规程，供 Cursor/Claude Code 等接入
- 分裂共形预测拒答机制，对库内无依据的问题输出告警

## 适用场景

- 在没有显卡的笔记本或内网主机上搭建本地私有文档知识库
- 让本地 AI Agent 按项目隔离查阅资料并要求给出可核验页码证据
- 逐页核对复杂办公文档解析是否漏字漏表

## 场景标签

`文档解析` `知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L13: **Reducio-rag** 是一个运行在你自己电脑或内网服务器上的本地知识库系统：它把 Word、PPT、Excel、PDF、扫描件、HTML、CSV、Markdown 等异构办公文档解析为统一的文档树（`DocTree`）与
> L29: - **面向端侧 Agent 的单工具重装 MCP + Skill**：内置零第三方 SDK 依赖的标准 `stdio` MCP Server（仅暴露唯一高内聚工具 `reducio_search`），支持 `1~4` 条 `{q

## 星数曲线

```mermaid
xychart-beta
    title "1wps67/Reducio-rag 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-07"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-04 4 → 2026-12-07 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `57772eced17c` · [字段定义](../../DATASET.md)*
