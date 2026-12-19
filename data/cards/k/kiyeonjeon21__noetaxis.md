# kiyeonjeon21/noetaxis

⭐ 27 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kiyeonjeon21/noetaxis) · [官网](https://noetaxis.dev) · 个人维护

**面向人与 agent 的本地数据工作区：沉淀可验证的数据理解**

以 Rust 构建的本地优先数据工作区，从源码构建两个二进制：CLI `noetaxis`（37 个子命令）与常驻守护进程 `noetaxisd`。读取 SQLite、DuckDB、CSV/Parquet/JSON 与 PostgreSQL，全部只读执行，在数据所在引擎上运行查询。提供列画像、关系发现、语义模型与词表、确定性引擎评估等数据智能能力，学习结果存入用户命名的图文件；守护进程管理工作区、会话与查询工件，支持跨设备会话续接。当前为预发布版本，agent 集成与移动客户端尚未交付。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 只读查询路由到 SQLite/PostgreSQL/内嵌 DuckDB，多数据文件可作视图联查
- 关系发现基于值重叠、名称相似性、类型匹配与基数形状四信号置信度打分
- 学习结果持久化为 Data Context Graph，支持 accept/reject 与修订历史
- 守护进程会话协议 v1：断连续跑、kill -9 后中断查询标记不重跑

## 适用场景

- 探索陌生数据库的表结构与表间关系
- 为数据集建立带人工审批的语义模型与术语表
- 在守护进程上管理长时查询并跨设备续接会话

## 场景标签

`数据分析` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L8: The unsolved problem is that **people and agents don't understand their data**: which tables exist, what each field 
> L43: `noetaxis profile`, `discover`, `model`, `resolve`, `metric` and `eval engine` are the data intelligence of Phase 3
> L73: The test `the_vertical_slice_runs_on_two_clients_against_postgres_and_a_local_dataset` in `crates/noetaxis-cli/test

## 星数曲线

```mermaid
xychart-beta
    title "kiyeonjeon21/noetaxis 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-16 27 → 2026-12-19 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b9c557a64b79` · [字段定义](../../DATASET.md)*
