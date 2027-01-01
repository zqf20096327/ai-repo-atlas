# gmickel/gno

⭐ 120 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/gmickel/gno) · [官网](https://www.gno.sh) · 个人维护

**本地知识引擎：混合检索+带引用回答+MCP，服务个人笔记与 AI 客户端**

面向本地文档（Markdown、PDF、Office、代码、邮件/日历导出）的知识引擎：BM25+向量混合检索、融合重排与元数据过滤，提供 CLI、WebUI、REST API、TypeScript SDK、MCP server 与 daemon 六种接口。回答由本地文档生成并带可溯源引用；Context Capsules 压缩检索上下文，`gno ask --verify` 对声明分类并在支持率不足时拒答。全部本地运行，无 GPU 要求，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25/向量/混合三种检索，融合重排且可解释
- Context Capsules 单次打包证据并记录未找到项
- `gno ask --verify` 声明级校验，支持率低于 100% 时拒绝草稿
- MCP/skill 一条命令接入 Claude Desktop、Cursor 等 10 个 AI 客户端

## 适用场景

- 把分散的笔记、代码与 PDF 统一进一个本地可检索知识库
- 让编码 agent 拥有带引用的本地记忆而不上传文档到云端
- 事后追溯某个结论依据的具体原文片段
- 通过 MCP 在 Claude Desktop/Cursor 中直接检索个人资料

## 场景标签

`知识库管理` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: A local knowledge engine for your notes, code, PDFs, and Office docs. Hybrid search, a browsable workspace with grap
> L35: **Answers with citations.** Ask a question in natural language and get an answer built from your own documents, wit
> L41: No GPU required, no account required, no telemetry. Free and MIT licensed.

## 星数曲线

```mermaid
xychart-beta
    title "gmickel/gno 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 116 --> 121
    line [117, 118, 120, 120]
```

2026-12-03 117 → 2027-01-01 120（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5ccd93f8a5b6` · [字段定义](../../DATASET.md)*
