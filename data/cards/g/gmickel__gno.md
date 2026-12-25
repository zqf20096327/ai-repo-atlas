# gmickel/gno

⭐ 118 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/gmickel/gno) · [官网](https://www.gno.sh) · 个人维护

**本地知识库引擎：混合检索+带引用的 LLM 回答，供个人与 AI 客户端使用**

面向本地笔记、代码、PDF 与 Office 文档的知识引擎：建立统一本地索引，提供 BM25、向量与混合三路检索（融合、重排、可解释），并用自有文档生成带引用的回答，支持 --verify 验证每个声明、低于支持度时拒绝输出。Context Capsules 将检索结果编译为带 token 预算与哈希的证据包。提供 CLI、Web UI、REST API、TypeScript SDK、MCP 服务器与守护进程六种接口，可一键接入十个 agent 客户端。需 Bun >=1.4.1，无需 GPU 与账号。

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

- BM25+向量+混合三路检索，融合重排且可解释
- --verify 对每个声明分类并低于 100% 支持时拒绝输出
- Context Capsules：单次证据包、全局 token 预算、内容哈希
- CLI/Web UI/REST/SDK/MCP/daemon 六接口共用一个索引

## 适用场景

- 让编码 agent 在不把文档发到云端的前提下检索本地知识
- 在 Markdown/PDF/Office 混合文件夹中做统一检索
- 事后取证：证明结论依据的具体原文
- 为 Claude/Cursor 等 AI 客户端配置 MCP 检索后端

## 场景标签

`RAG` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: A local knowledge engine for your notes, code, PDFs, and Office docs. Hybrid search, a browsable workspace with grap
> L35: **Answers with citations.** Ask a question in natural language and get an answer built from your own documents, wit
> L50: |**Verified answers**|`gno ask --verify` generates against one closed Capsule, classifies every substantive claim, 

## 星数曲线

```mermaid
xychart-beta
    title "gmickel/gno 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 116 --> 119
    line [117, 118, 118]
```

2026-11-26 117 → 2026-12-25 118（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0af20b4734dd` · [字段定义](../../DATASET.md)*
