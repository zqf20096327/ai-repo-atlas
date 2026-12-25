# alvertogit/bigdata_docker

⭐ 19 · Python · 推送 2026-12-20 · [GitHub](https://github.com/alvertogit/bigdata_docker) · 个人维护

**给数据科学场景的 Spark/Hadoop 容器化集群模板**

以 Docker Compose 编排的一套大数据集群环境：master/worker 节点运行 Spark 4.x 与 HDFS 存储，master 节点预装 Maven 与 Python 数据科学虚拟环境（TensorFlow、scikit-learn、XGBoost、Pandas 等）。README 给出构建与启动命令、Scala 与 Python 示例应用的运行方式、Jupyter Lab 远程启动命令，worker 数量可通过修改 docker-compose 文件扩展。需已安装 Docker 与 Docker Compose 的主机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Docker Compose 一键构建 Spark master/worker 集群并挂载 HDFS 存储
- master 节点预装 Python 数据科学虚拟环境与 Jupyter Lab
- 含 Scala（Maven 编译）与 Python 示例应用及 Notebook
- worker 节点数量可通过修改 docker-compose 文件增加

## 适用场景

- 在本地或服务器上搭建 Spark+HDFS 容器化集群做大数据处理
- 用 Jupyter Notebook 连接 Spark 集群做数据分析与模型训练
- 参考 Scala+Python 双语言的大数据应用示例结构

## 场景标签

 · 领域:大数据/数据科学基础设施

## 证据(README 行号)

> L3: This repository stores all the required components to build a containerized cluster for [Big Data] and [Data Science
> L87: 1. Containerized [Big Data] cluster: It shall be the base of the system and it can allow to run large files process
> L89: 3. [Python] [Data Science] applications: It shall employ [Python] [Data Science] libraries to use [machine learning

## 星数曲线

```mermaid
xychart-beta
    title "alvertogit/bigdata_docker 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `378c9f976dba` · [字段定义](../../DATASET.md)*
