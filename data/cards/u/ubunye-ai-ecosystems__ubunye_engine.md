# ubunye-ai-ecosystems/ubunye_engine

⭐ 18 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/ubunye-ai-ecosystems/ubunye_engine) · [官网](https://ubunye-ai-ecosystems.github.io/ubunye_engine/) · 组织维护

**配置驱动的 Spark 数据与 ML 流水线框架，跨环境复用**

以 YAML 配置加 Python 任务类的方式描述数据流水线，由框架处理连接、计算引擎（Apache Spark 或无 Java 的 pandas）与读写循环。同一任务目录可在笔记本、Docker、Kubernetes、云集群与 Databricks 上运行而无需改代码。每次运行可留下含行哈希的 run record，支持 ubunye plan/doctor 运行前检查与 ubunye prove 跨环境结果比对；连接器、后端、模型注册表等通过插件扩展。文档列出语言模型步骤作为可选能力，并明确其非 agent 框架、非编排器、非计算引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一任务文件夹无需改代码运行于 pandas/Spark/K8s/Databricks 等七种环境并经哈希比对
- 每次运行生成含行哈希的 run record，可用 ubunye prove 精确比对两次运行
- ubunye plan/doctor 在数据移动前报告将失败的原因
- 连接器、后端、模型注册表、run record 存储均以插件形式外接

## 适用场景

- 在笔记本开发 ETL 任务后原样部署到集群或 Databricks
- 需要可复现并审计每次数据运行记录的 ML 流水线
- 将流水线导出为 Airflow DAG 或 Databricks 作业

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L19: **Ubunye Engine writes that plumbing for you.** You describe what to read and write in a
> L95: - Not an agent framework: use LangChain or CrewAI for that.
> L103: **Not yet:** data drift detection is a pattern you write in a task, not a built-in

## 星数曲线

```mermaid
xychart-beta
    title "ubunye-ai-ecosystems/ubunye_engine 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-09", "2026-12-22"]
    y-axis "stars" 15 --> 19
    line [16, 18, 18]
```

2026-11-23 16 → 2026-12-22 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e1219d0759a0` · [字段定义](../../DATASET.md)*
