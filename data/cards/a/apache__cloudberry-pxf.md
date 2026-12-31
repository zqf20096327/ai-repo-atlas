# apache/cloudberry-pxf

⭐ 14 · Java · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/apache/cloudberry-pxf) · [官网](https://cloudberry.apache.org) · 组织维护

**让 Cloudberry/Greenplum 分布式数据库查询外部数据文件的扩展框架**

PXF 是 Apache Cloudberry（孵化中）的可扩展外部数据访问框架：通过内置连接器读取 HDFS 文件、Hive 表、HBase 表及 JDBC 可访问的数据库，并允许用户自建连接器接入其他存储或处理引擎。仓库包含外部表协议处理器、FDW 扩展、服务端代码与插件、CLI 及针对多数据源的集成测试。构建需 GCC/make/maven、JDK 17 或 21、Go 1.25+，运行依赖已安装的 Cloudberry 集群，提供基于 Docker 的单集群 Hadoop 开发环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 HDFS、Hive、HBase、JDBC 等数据源连接器
- 支持用户自定义连接器接入其他存储或处理引擎
- 提供 Makefile 构建、CLI（pxf prepare/start/restart）与 IntelliJ 调试指引
- 提供含 Cloudberry、Hadoop、PXF 的 Docker 开发环境

## 适用场景

- 在 Cloudberry 中直接查询 HDFS/Hive/HBase 中的外部数据
- 通过 JDBC 连接器访问外部数据库表
- 本地开发并调试 PXF 服务器端插件

## 场景标签

 · 领域:数据库/大数据

## 证据(README 行号)

> L13: PXF is an extensible framework that allows a distributed database like Greenplum and Apache Cloudberry to query ext
> L14: PXF includes built-in connectors for accessing data that exists inside HDFS files, Hive tables, HBase tables, JDBC-

## 星数曲线

```mermaid
xychart-beta
    title "apache/cloudberry-pxf 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `fab01ba0697c` · [字段定义](../../DATASET.md)*
