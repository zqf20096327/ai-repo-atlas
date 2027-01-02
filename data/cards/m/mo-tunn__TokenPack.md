# mo-tunn/TokenPack

⭐ 15 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/mo-tunn/TokenPack) · 个人维护

**把长文档/代码库按 token 预算压缩成证据密集的 LLM 上下文**

本地运行的上下文打包 CLI/MCP 服务：将文档、代码、PDF、表格、文件夹做结构感知分块，用本地嵌入与证据混合评分排序，在 token 预算内贪心选取最高价值片段，输出 Markdown 上下文文件供任意 LLM/agent 使用。打包过程不调用 LLM，可选接入 LLMLingua/LongLLMLingua 做二级压缩。提供 MCP 工具 pack_context/read_packed_context，默认限制在 --workspace 内读写。README 附带 QASPER/LongBench v2 实验数据并声明其为探索性结果，许可为 Business Source License 1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构感知分块 + 证据混合评分 + 预算贪心打包，过程不调用 LLM
- 支持 txt/md/PDF/HTML/CSV/JSON/Office 及多语言代码文件
- 可作本地 stdio MCP 服务器供 agent 调用（pack_context/read_packed_context）
- 可选 LLMLingua/LongLLMLingua 二级压缩（需 compression extra）

## 适用场景

- 把论文 PDF 压缩到指定 token 预算再喂给聊天模型
- 把整个代码仓库打包成单个上下文文件供 agent 阅读
- 通过 MCP 让本地 agent 处理大型工作区而无需上传全部文件

## 场景标签

`RAG` `语义搜索` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L14: TokenPack-RAG selects the most useful parts of documents, code, PDFs, tables, and folders under a strict token budg
> L39: - Helps agents work with large local workspaces through MCP without uploading everything.
> L169: Run TokenPack-RAG as a local stdio MCP server:

## 星数曲线

```mermaid
xychart-beta
    title "mo-tunn/TokenPack 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `33820f903502` · [字段定义](../../DATASET.md)*
