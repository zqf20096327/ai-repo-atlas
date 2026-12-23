# alvertogit/bigdata_docker

⭐ 19 · Python · 推送 2026-12-20 · [GitHub](https://github.com/alvertogit/bigdata_docker) · 个人维护

**给数据开发者的 Docker 化 Spark+Hadoop 大数据数据科学集群模板**

该仓库提供用 Docker Compose 构建容器化大数据集群所需的全部组件：默认创建一个 Spark master 与一个 worker 节点，运行 Spark 作为数据引擎、HDFS 做存储，master 节点附带 Maven、Scala 编译环境与 Python 数据科学虚拟环境（TensorFlow/Keras、scikit-learn、XGBoost、TPOT 等，经 requirements.txt 定义）。仓库含 Scala 示例应用（Maven 编译、spark-submit 运行）、Python 示例应用与 Jupyter Lab 远程 Notebook 用法；通过修改 docker-compose 文件增加 worker 数量。运行依赖 Docker 与 Docker Compose。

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

- docker compose build/up 即可启动 Spark master+worker 集群，含 HDFS 存储
- master 节点内置 Python 数据科学虚拟环境（TensorFlow、scikit-learn、XGBoost、TPOT 等）
- 提供 Scala（Maven 编译）与 Python 两类示例应用及 spark-submit 运行命令
- Jupyter Lab 可在 master 节点远程启动并通过浏览器访问

## 适用场景

- 本地快速搭建可扩展的 Spark+HDFS 大数据实验集群
- 在集群上处理大文件并训练预测模型
- 通过 Jupyter Notebook 做数据分析与模型测试
- 学习 Scala/Python 大数据应用的开发与部署流程

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: This repository stores all the required components to build a containerized cluster for [Big Data] and [Data Science
> L95: The system has to be a scalable solution. Thus the applications shall be deployed in a [Big Data] cluster built on 
> L99: The containers shall run [Spark] as data engine and [HDFS] for storage in master and worker nodes. The [Spark] mast

## 星数曲线

```mermaid
xychart-beta
    title "alvertogit/bigdata_docker 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-24 19 → 2026-12-23 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2faaafcced33` · [字段定义](../../DATASET.md)*
