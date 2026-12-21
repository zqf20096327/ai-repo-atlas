# hexxla/hexxladb

⭐ 30 · Go · MIT · 推送 2026-11-11 · [GitHub](https://github.com/hexxla/hexxladb) · [官网](https://hexxladb.mintlify.app/) · 组织维护

**Go 嵌入式六边形网格数据库：面向记忆场景的检索与修订**

以 Go 库形式进程内运行的嵌入式数据库，将记录存储为稀疏六边形网格上的单元格，支持文本/标签/向量检索、环形邻域扩展、图边遍历、MVCC 版本历史与矛盾/更替记录（seams）。每个单元格可携带来源、置信度与有效期窗口。提供终端 TUI 浏览器，其可选语义检索模式使用本地 Ollama。当前为 alpha 状态，未获生产级签核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六边形网格坐标存储，Morton 键与环形扫描
- MVCC 修订历史与有效期窗口
- seams 记录矛盾与更替关系
- 可选 HNSW 向量检索（近似）

## 适用场景

- 为 agent 构建带来源与置信度的记忆存储
- 按主题邻域组织记录并做有界上下文检索
- 需要版本修订与矛盾追踪的记录管理

## 场景标签

`向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An embedded Go database for topic neighborhoods, bounded retrieval, and explicit revisions.**
> L17: HexxlaDB stores records as cells on a sparse hex grid. Search by text, tags,
> L116: assistant-response helpers are also available. Embeddings, derived facets,
> L141: when its content changes; the native library does not generate embeddings.

## 星数曲线

```mermaid
xychart-beta
    title "hexxla/hexxladb 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-30", "2026-12-02", "2026-12-21"]
    y-axis "stars" 29 --> 32
    line [30, 31, 30, 30]
```

2026-11-22 30 → 2026-12-21 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `469b1d4f7319` · [字段定义](../../DATASET.md)*
