# LEVOGNE/airust

⭐ 13 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/LEVOGNE/airust) · [官网](https://docs.rs/airust) · 个人维护

**Rust 知识/记忆引擎：为 AI 代理做本地检索与证据返回**

模块化的 Rust 原生知识与记忆引擎，面向 AI 代理与本地 LLM 应用：在内存中索引应用记录，用 BM25 或 TF-IDF 词法检索，无需语言模型、服务器或云服务。可选 Cargo feature 提供版本化记录、持久存储、应用提供的嵌入与混合排序、绑定文档修订版的证据引用，以及只读 MCP 服务器（stdin/stdout 暴露 5 个工具）。产品本身不生成答案，回答由应用或其模型完成；检索分数是相关性值而非概率。提供约 13–16 MB 的单一服务器二进制与内置终端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25/TF-IDF 词法检索核心，无需语言模型或外部服务
- 可选 feature：文档坐标引用、混合排序、重排、嵌入、SQLite 存储
- 只读 MCP 服务器，向代理暴露 5 个工具
- 单一二进制约 13–16 MB，空闲内存约 12–14 MB

## 适用场景

- 为本地 LLM 应用提供可引用原文的检索层
- 让 MCP 客户端代理读取本地知识文件
- 管理需要版本化与溯源的知识记录

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: AIRust is a modular Rust-native knowledge and memory engine for AI agents and local LLM applications. Its small core
> L9: AIRust stores, finds and returns evidence. It does not generate answers and it is not a complete AI platform: the ap

## 星数曲线

```mermaid
xychart-beta
    title "LEVOGNE/airust 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-11-30 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0d25961ffcb9` · [字段定义](../../DATASET.md)*
