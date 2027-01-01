# lightonai/next-plaid

⭐ 638 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lightonai/next-plaid) · [官网](https://lightonai.github.io/next-plaid/) · 组织维护

**本地多向量检索引擎与终端语义代码搜索工具**

NextPlaid 是本地优先的多向量检索数据库，通过 REST API 提供服务，内置 ONNX 编码、内存映射索引、2/4-bit 乘积量化、增量更新与 SQLite 元数据预过滤。ColGREP 基于其构建，面向终端与编码 agent 提供语义代码搜索，检索结合正则过滤与语义排序，全部本地运行，代码不离开机器；`--agent` 模式由 2B 本地搜索模型反复调用 colgrep 并返回精确代码行。单 Rust 二进制，无服务器依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多向量检索：每文档约 300 个 128 维嵌入，MaxSim 查询，配合量化与内存映射索引
- ColGREP 单 Rust 二进制，本地运行，正则过滤结合语义排序
- agent 模式：本地 2B 搜索模型探索代码库并返回回答问题的精确代码行
- 提供 Claude Code、Codex、GitHub Copilot 等 8 种编码 agent 集成

## 适用场景

- 在终端里对代码库做语义搜索，结合正则精确定位代码
- 让编码 agent 把搜索委托给本地模型，节省主模型上下文
- 自建多向量文本检索服务（REST API + Python 客户端/CLI）
- 离线环境下检索代码，代码不出本机

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L2:  NextPlaid is a multi-vector search engine. ColGREP is semantic code search, built on it.
> L132: A local-first multi-vector database with a REST API. It's what powers ColGREP under the hood, but it's a general-p
> L96: **Agent mode.** Your coding agent (Claude, GPT, Gemini, …) can call `colgrep` itself, or hand the whole question to

## 星数曲线

```mermaid
xychart-beta
    title "lightonai/next-plaid 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 625 --> 639
    line [626, 627, 628, 629, 632, 633, 634, 635, 636, 637, 638]
```

2026-12-02 626 → 2027-01-01 638（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1bfb04f2ebb9` · [字段定义](../../DATASET.md)*
