# arc-labs-ai/brain-db

⭐ 100 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/arc-labs-ai/brain-db) · [官网](https://docs.arc-labs.ai) · 组织维护

**为多租户 AI 代理提供带溯源与双时态记忆的数据库**

面向为众多终端用户持有记忆的应用构建的记忆数据库：代理以自然语言写入，按语义读取，而非按 key。它自持存储、线协议与索引，用单进程替代向量库、图库、全文索引与抽取管线的组合。多租户按 (namespace, space) 构造隔离，行按 subject 端到端加密，销钥即擦除并出具签收回执。运行时为 Linux-only（依赖 io_uring 等，内核 ≥5.15），Rust 编写，Apache-2.0，处于 pre-release。SDK 提供 Rust/Python/TypeScript。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 融合语义（HNSW）、词法（tantivy BM25）与图（实体/关系/声明）三路召回
- 多租户构造隔离 + 按 subject 加密封存，销钥擦除并出具签名回执
- 三层抽取管线（模式→分类器→LLM）派生实体、声明与关系，带证据回溯
- 声明式读取形状：PASSAGES/SINGULAR/SET/CONTESTED/EMPTY，显式空结果

## 适用场景

- 为多租户 agent 应用集中托管每个终端用户的长期记忆
- 需要按用户销毁数据并取得合规回执的场景
- 替代向量库+图库+全文索引的多组件拼接方案
- 对记忆做双时态有效性查询与溯源审计

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L11: **A memory engine for AI agents.** Your agent writes what it learns in natural
> L17: It is built for applications that hold memory **on behalf of many end users**.
> L41: `brain-sdk` (Rust, Python,

## 星数曲线

```mermaid
xychart-beta
    title "arc-labs-ai/brain-db 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 47 --> 104
    line [51, 54, 64, 65, 70, 76, 77, 83, 93, 95, 96, 100, 100]
```

2026-12-03 51 → 2027-01-01 100（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0a324ab8384b` · [字段定义](../../DATASET.md)*
