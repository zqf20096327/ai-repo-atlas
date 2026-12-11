# Jason1008Jia/Dojao

⭐ 93 · Java · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Jason1008Jia/Dojao) · 个人维护 · 中文 README

**给数据分析师的分布式联邦查询引擎，控制台内置 AI 问数**

分布式 MPP 计算引擎，两层能力：SQL 层通过三段名对 MySQL/TiDB/Doris/PostgreSQL/SQL Server/Oracle/Hive/ClickHouse/Excel 做跨源联邦查询；Python 统计量/小模型经 Arrow Flight sidecar 注册为 SQL 函数，不写 JVM。聚合/窗口/排序采用减量式磁盘溢写，内置 Web 控制台观测查询进度、内存与溢写。AI 为控制台一层（ReAct Agent，13 个工具，OpenAI 兼容端点），非 SQL 语法一部分。需 JDK 21 构建，发行包解压即用，支持单进程或组集群。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 一条 SQL 跨九类数据源联邦查询，数据不搬迁
- Python UDF/UDAF 经 Arrow Flight sidecar 注册，协议语言中立
- 减量式磁盘溢写，多盘轮转与盘满保护
- 控制台内置 ReAct Agent：13 个工具、角色授权、DDL 人工确认

## 适用场景

- 用一条 SQL 联合查询分散在多个数据库里的业务数据
- 把 Python 统计函数或小模型直接当 SQL 函数调用
- 内存紧张的小集群上跑聚合/排序并避免 OOM
- 在控制台用自然语言完成取数、执行 SQL 与出图

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L15: Dojao 不是一个数据库，也不只是一个查询引擎。它是一个**面向数据科学家和分析师的分布式计算引擎**，能力分两层：
> L20:  AI 在**控制台**里，不是 SQL 语法的一部分（引擎本身没有 AI 函数）。
> L89: |**联邦查询**|一条 SQL 跨 MySQL / TiDB / Doris / PostgreSQL / SQL Server / Oracle / Hive / ClickHouse / Excel 读取，三段名 `cata

## 星数曲线

```mermaid
xychart-beta
    title "Jason1008Jia/Dojao 星数(近 10 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-12-04", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 102
    line [3, 7, 8, 11, 12, 53, 57, 58, 93, 93]
```

2026-11-13 3 → 2026-12-11 93（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `007eec631515` · [字段定义](../../DATASET.md)*
