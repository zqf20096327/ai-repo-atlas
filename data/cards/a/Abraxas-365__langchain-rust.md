# Abraxas-365/langchain-rust

⭐ 1,383 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Abraxas-365/langchain-rust) · 组织维护

**Rust 版 LangChain：供开发者用 Rust 构建 LLM 应用**

LangChain 的 Rust 语言实现，提供 LLM 接入（OpenAI、Azure、Ollama、Claude、DeepSeek 等）、嵌入、多种向量库、Chain 编排、输出解析、持久化记忆、带工具的 Agent、语义路由与文档加载器（PDF/Pandoc/HTML/CSV/Git/源码等）。通过 cargo 以库形式安装，向量库等后端以 feature flag 按需启用，依赖 serde_json。面向使用 Rust 编写 LLM 应用的开发者。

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

- 支持 OpenAI/Azure/Ollama/Claude/DeepSeek 等 LLM 后端与响应缓存
- 内置 11 种向量存储与带工具的 Agent、ReAct 回退、流式事件
- 多种 Chain（SQL、Q&A、Router、Constitutional 等）与持久化记忆
- 文档加载器覆盖 PDF/Pandoc/HTML/CSV/Git 提交/源码/Notion 导出

## 适用场景

- 用 Rust 构建对话式检索问答应用
- 为 Rust 项目接入多种 LLM 提供商并做缓存
- 基于向量库实现语义检索与 RAG 链路
- 在 Rust Agent 中挂载自定义工具与网络搜索

## 场景标签

`Agent 框架` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L13: This is the Rust language implementation of LangChain.
> L17: - LLMs
> L52: - Chain

## 星数曲线

```mermaid
xychart-beta
    title "Abraxas-365/langchain-rust 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1363 --> 1384
    line [1364, 1365, 1364, 1365, 1366, 1367, 1372, 1374, 1376, 1377, 1380, 1383, 1383]
```

2026-11-19 1,364 → 2026-12-18 1,383（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c7233ad667bc` · [字段定义](../../DATASET.md)*
