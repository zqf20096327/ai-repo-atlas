# Koldim2001/MLflow_tracking

⭐ 34 · Jupyter Notebook · 推送 2026-12-08 · [GitHub](https://github.com/Koldim2001/MLflow_tracking) · 个人维护

**用 Docker 部署 MLflow 追踪 PyTorch 与 Sklearn 实验的示例工程**

演示如何使用 MLflow 记录 PyTorch 与 scikit-learn 训练实验的参数、指标与模型工件。主分支通过 Docker Compose 部署 MLflow 服务端，配套 PostgreSQL 存储元数据、SeaweedFS 对象存储保存模型文件与图表，提供网页 UI 与 S3 API 访问，数据以命名卷持久化。附带三个 Jupyter Notebook：PyTorch 训练追踪、Titanic 决策树实验记录、boto3 操作 S3 存储，并支持容器内自动执行 Notebook 校验。面向需要搭建本地实验追踪环境的开发者与研究人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Docker Compose 一键部署 MLflow + PostgreSQL + SeaweedFS
- 实验参数、指标与模型工件写入数据库与对象存储并持久化
- 三个 Jupyter Notebook 覆盖 PyTorch/Sklearn 训练追踪与 S3 操作
- 提供 MLflow UI 与 SeaweedFS Filer UI 浏览实验数据

## 适用场景

- 为 PyTorch/Sklearn 训练搭建本地实验追踪服务
- 用对象存储和数据库持久化管理模型工件
- 通过 Notebook 逐步学习 MLflow 记录实验的流程

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L1: # Использование MLflow для трекинга экспериментов PyTorch и Sklearn
> L11: В данной **main** ветке представлен пример №3. Как раз тут развернем объектное хранилище и базу данных с помощью Do

## 星数曲线

```mermaid
xychart-beta
    title "Koldim2001/MLflow_tracking 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 31 --> 35
    line [32, 34, 34]
```

2026-11-20 32 → 2026-12-19 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c68123070b43` · [字段定义](../../DATASET.md)*
