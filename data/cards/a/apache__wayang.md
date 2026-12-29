# apache/wayang

⭐ 292 · Java · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/apache/wayang) · [官网](https://wayang.apache.org/) · 组织维护

**为数据工程师提供一次编写、跨多引擎运行的数据管道系统**

Apache Wayang 是跨平台数据处理系统：用户面向单一 Java/Scala/SQL API 编写管道，注册已有的执行引擎（Local Java、Spark、Flink、Postgres、SQLite、Kafka、TensorFlow 等），由基于成本的优化器为每个算子选择执行平台，也可把单个作业拆分到多个引擎。插件架构使新增算子与平台不需改动内部实现。分发方式为 Maven Central 依赖或源码构建，运行需 Java 17 并配置 JVM 模块开放参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 API 编写管道，可注册多个执行引擎
- 基于成本的优化器按算子粒度跨引擎分配执行
- 插件架构支持扩展新算子与新平台
- 提供 Java/Scala/SQL 三种 API

## 适用场景

- 数据增长后不重写管道即可切换或增加执行引擎
- 同一作业内混合本地与分布式执行以控制成本
- 在 Java/Scala 项目中以统一 API 处理批数据

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: You write your pipeline against a single API, then decide how it runs. Point it at one engine and it runs there. Or
> L26: Wayang sits one level up. You write a pipeline against Wayang's API and register the engines you *have*. Then it's 
> L111: - `wayang-java`, `wayang-spark`, `wayang-flink`, `wayang-postgres`, `wayang-sqlite3`, `wayang-giraph`, `wayang-ten

## 星数曲线

```mermaid
xychart-beta
    title "apache/wayang 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 284 --> 293
    line [285, 286, 287, 288, 289, 290, 291, 292, 292]
```

2026-11-30 285 → 2026-12-29 292（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `eda17e27eff0` · [字段定义](../../DATASET.md)*
