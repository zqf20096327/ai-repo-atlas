# YanivZalach/IceGraph

⭐ 27 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/YanivZalach/IceGraph) · [官网](https://yanivzalach.github.io/IceGraph-Site/) · 个人维护

**Apache Iceberg 表的交互式元数据图可视化调试平台**

面向数据工程师的 Apache Iceberg 调试与可视化平台：以只读方式连接生产表，通过交互式图形界面展示快照、manifest、数据文件与删除文件，支持追踪元数据演化、schema 变更与提交历史，并提供分区/文件层级浏览。支持 Iceberg 格式 v1/2/3，后端可选 Spark Connect、DuckDB Quack 服务器或本地 PyIceberg catalog。附带 Python 客户端与 CLI，可选开启基于 OpenAI 兼容 API 的 AI 问答助手。通过 Docker、桌面安装包或源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读连接生产 Iceberg 表，图形化展示快照/manifest/数据文件层级
- 快照与元数据 lineage 追踪（提交、schema 变更、历史）
- 三种后端：Spark Connect、DuckDB Quack、PyIceberg catalog
- icegraph-client 提供 Python 客户端与 CLI 访问元数据

## 适用场景

- 调试生产环境中 Iceberg 表的异常状态
- 追踪表 schema 与快照随时间的演化过程
- 学习理解 Iceberg 内部元数据结构
- 通过 CLI 脚本化查询表与快照信息

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **IceGraph** is an interactive Apache Iceberg debugging and visualization platform that provides a hierarchical, gra
> L96: IceGraph can show an **Ask AI** button on the snapshot selection page and the table pages that answers questions ab
> L106: The user chooses which parts of the table metadata loaded in the browser are sent with each question. That context

## 星数曲线

```mermaid
xychart-beta
    title "YanivZalach/IceGraph 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-23", "2026-12-26"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-27 26 → 2026-12-26 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `10de686246ca` · [字段定义](../../DATASET.md)*
