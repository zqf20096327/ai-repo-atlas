# nczz/pi-knowledge

⭐ 38 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/nczz/pi-knowledge) · [官网](https://www.npmjs.com/package/pi-knowledge) · 个人维护

**为 Pi 等 coding agent 提供本地 RAG 知识库的服务器**

面向 Pi、OMP 及 MCP 兼容编码代理的本地优先 RAG 知识服务器：将代码库、文档、PDF、URL 与笔记索引为持久知识库，通过共享 daemon 提供检索。混合检索结合 BM25 与语义向量及加权分数融合，支持 AST 代码分块、符号查找、可选 cross-encoder 重排、索引诊断与增量重建。本地嵌入默认无需 API key，数据保持本地；MCP 通道默认只读并可配置能力边界。npm 安装，Pi/OMP 走扩展入口，外部客户端走独立 MCP 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 + 语义向量混合检索与加权分数融合
- 支持 TS/JS/Py/Go/Rust/Java 等 10 种语言的 AST 代码分块与符号索引
- 本地嵌入运行无需 API key，数据默认留在本地
- knowledge_doctor 诊断与 persisted 进度的大项目索引稳定性机制

## 适用场景

- 让 coding agent 跨会话检索项目代码与文档知识
- 索引大型仓库并增量更新而非每次全量重建
- 在私有代码不上传的前提下为 agent 提供语义搜索

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Local-first RAG knowledge server for Pi, OMP, and MCP-compatible coding agents.
> L5: Index your codebase, docs, PDFs, URLs, and notes into persistent knowledge bases shared through a profile daemon. `p
> L7: Pi and OMP use the packaged extension entry with their native hooks and tool guidance. External agents use the stand

## 星数曲线

```mermaid
xychart-beta
    title "nczz/pi-knowledge 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-28", "2026-12-07"]
    y-axis "stars" 30 --> 40
    line [31, 34, 36, 38, 39, 38, 38]
```

2026-11-07 31 → 2026-12-07 38（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `41815f0af999` · [字段定义](../../DATASET.md)*
