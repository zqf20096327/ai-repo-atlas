# Abraxas-365/langchain-rust

⭐ 1,392 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Abraxas-365/langchain-rust) · 组织维护

**给 Rust 开发者提供构建 LLM 应用的 LangChain 库**

LangChain 的 Rust 语言实现，以 Rust crate 形式提供，覆盖 LLM 客户端（含响应缓存、推理输出、提示缓存）、嵌入、12 种向量库、多类 Chain、输出解析器、持久化记忆、带工具的 Agent（含流式事件与取消、追踪 span）及搜索/计算等工具，并支持 PDF/HTML/CSV/Notion 等文档加载。安装通过 cargo add，按向量库后端选择 feature flag；serde_json 为必需依赖，sqlite/postgres/surrealdb 为可选 feature。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持多种 LLM 与嵌入后端，含响应缓存与推理/提示缓存
- 12 种向量库与持久化记忆（SQLite/Postgres/Redis/MongoDB）
- Chat Agent with Tools、ReAct agent、流式事件与追踪 span
- PDF/HTML/CSV/Pandoc/Git/Notion 等文档加载器

## 适用场景

- 用 Rust 组合 Chain 构建 LLM 应用
- 接多种向量库搭建检索问答流程
- 给 Agent 挂搜索、计算等自定义工具

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L13: This is the Rust language implementation of LangChain.
> L17: - LLMs
> L181: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "Abraxas-365/langchain-rust 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1370 --> 1394
    line [1372, 1374, 1376, 1377, 1380, 1383, 1382, 1384, 1386, 1389, 1390, 1392, 1391, 1392, 1392]
```

2026-12-04 1,372 → 2027-01-02 1,392（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1a7551c29527` · [字段定义](../../DATASET.md)*
