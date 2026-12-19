# EllisMorrow/Caelune

⭐ 45 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/EllisMorrow/Caelune) · [官网](https://ellismorrow.github.io/Caelune/) · 个人维护 · 中文 README

**本地优先的私人文档检索工具，含 Windows 桌面应用与只读 MCP 服务器**

面向在本地保管 Markdown、PDF、Tika 支持文档的个人用户：从本地文件构建可搜索索引，混合 SQLite FTS5 词法召回、LanceDB 向量检索（BAAI/bge-m3）、结构信号与可选重排（bge-reranker-v2-m3），查询各阶段可见并可复制带来源标签的上下文。桌面端管理数据根目录、Runtime 组件、模型与实时监视；MCP 服务器以两个只读工具向 AI 客户端暴露检索，不能建索引或改配置。需 64 位 Windows，CPU 可运行，GPU 加速可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：FTS5 词法召回 + LanceDB 向量检索 + 可选重排
- 只读 MCP 服务器，支持 Claude Desktop、Cursor、Cline 等客户端接入
- Markdown/Logseq 结构感知与 PDF、Tika 扩展索引
- 事件驱动实时监视与增量更新，本地优先存储

## 适用场景

- 为本地 Obsidian/Logseq 笔记库构建可搜索索引
- 让 MCP 类 AI 客户端检索私人文档并带来源引用
- 离线/本地环境下对 PDF 与多种格式文档做语义搜索

## 场景标签

`知识库管理` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **A local-first Windows desktop app and read-only MCP server for searching private Markdown, PDF, and Tika-backed kn
> L22: Caelune builds searchable indexes from knowledge you already keep on your own computer. It combines exact-text retr
> L90: - **Read-only MCP access** — MCP clients can inspect readiness and search, but cannot build indexes, delete data, o

## 星数曲线

```mermaid
xychart-beta
    title "EllisMorrow/Caelune 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-18", "2026-12-19"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-11-20 44 → 2026-12-19 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `616178d5f60b` · [字段定义](../../DATASET.md)*
