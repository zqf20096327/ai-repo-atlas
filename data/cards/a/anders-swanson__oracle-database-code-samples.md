# anders-swanson/oracle-database-code-samples

⭐ 43 · Java · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/anders-swanson/oracle-database-code-samples) · [官网](https://anders-swanson.github.io/oracle-database-code-samples/#/) · 个人维护

**Oracle AI Database 的多语言示例代码集**

面向 Oracle AI Database 开发者的示例代码仓库，主体为 Java 模块，另含 Python、Go、TypeScript/NodeJS 与 PL/SQL 样例。内容覆盖 AI Vector Search、混合检索、JSON Duality Views、TxEventQ 事件流、属性图、空间查询、JDBC 追踪与 Spring Boot 集成等场景，多个示例使用容器化的 Oracle AI Database Free 配合 Testcontainers 运行。测试通过浏览器站点或按目录浏览各模块 README 查找示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Java 为主的示例集，含 Python/Go/TypeScript/PL/SQL 样例
- AI Vector Search 与 JDBC 混合检索（向量+关系过滤+JSON 元数据）参考实现
- TxEventQ 事务事件队列：Kafka 迁移、JMS、多库传播等示例
- Oracle AI Database Free + Testcontainers 的本地测试容器方案

## 适用场景

- 学习 Oracle AI Database 向量检索与语义搜索的 JDBC 写法
- 参考将 Kafka 应用迁移到 TxEventQ 的做法
- 搭建 Spring Boot 与 Oracle 数据库集成（JPA/UCP/可观测性）的样例工程
- 本地用 Testcontainers 跑一次性数据库容器做测试

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: Each module in this project contains a separate Oracle AI Database sample, mainly implemented in Java. Use the READ
> L22: Collection of Java samples and demo applications using Oracle AI Database, with a focus on the converged database a
> L26: |AI Vector Search|Implement AI Vector Search with Oracle AI Database over JDBC to find semantically similar documen

## 星数曲线

```mermaid
xychart-beta
    title "anders-swanson/oracle-database-code-samples 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-11-06 43 → 2026-12-06 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `b8a04d20ccd9` · [字段定义](../../DATASET.md)*
