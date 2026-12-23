# dkylewillis/vera

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/dkylewillis/vera) · 个人维护

**把文档转成可离线搜索的 .vera 档案并供 AI agent 调用的检索工具**

VERA 将 PDF、Office、Markdown 等文档转换为单个 SQLite 格式的 .vera 档案，内含文本、嵌入向量、关键词索引、引用与来源，复制即用、无需数据库服务器。支持关键词/语义/混合三种检索模式，默认 hashing 嵌入器离线可用，可选 sentence-transformers 或 OpenAI 嵌入。提供 CLI、Python API、MCP 服务、Windows 桌面应用（含 PDF 查看与引用高亮），并带元数据过滤与 OCR。标注为 experimental、pre-1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文档转单个 SQLite 档案，含嵌入、索引与引用，无需数据库服务器
- keyword/semantic/hybrid 三种检索模式，默认离线 hashing 嵌入器
- 内置 PDF 自动 OCR，英文 OCR 数据随包附带
- 提供 CLI、Python API、MCP、Agent Skill 与 Windows 安装包多种接入方式

## 适用场景

- 把 PDF/Office 文档库做成可离线全文与语义搜索的档案
- 给能执行命令或 MCP 的 AI agent 提供带引用的文档检索
- 本地无 API key 环境下对文档做关键词与元数据过滤检索

## 场景标签

`RAG` `语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L9: VERA turns documents into searchable `.vera` files. Each file holds the text,
> L101: Keyword search needs no embedding model. Semantic and hybrid search need the
> L212: - **MCP:** install `vera[mcp]` and run `vera mcp`. Search with `output: "compact"`

## 星数曲线

```mermaid
xychart-beta
    title "dkylewillis/vera 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-24 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f83b766671ad` · [字段定义](../../DATASET.md)*
