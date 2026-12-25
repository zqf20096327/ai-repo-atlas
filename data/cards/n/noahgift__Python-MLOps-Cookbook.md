# noahgift/Python-MLOps-Cookbook

⭐ 440 · Jupyter Notebook · CC0-1.0 · 推送 2026-12-24 · [GitHub](https://github.com/noahgift/Python-MLOps-Cookbook) · [官网](https://www.coursera.org/learn/machine-learning-with-databricks-and-mlflow?utm_source=github&utm_medium=repo_website&utm_campaign=funnel_2026q4&utm_content=Python-MLOps-Cookbook) · 个人维护

**MLOps 教程示例：容器化 Flask 预测服务部署到多家云**

配套 Practical MLOps 书籍与 Duke Coursera 课程的示例仓库：一个容器化的 Flask 机器学习微服务，提供 MLB 球员身高预测 CLI 与 HTTP 接口，并支持模型重训练。仓库演示 Makefile、测试、lint、GitHub Actions 自动构建镜像并推送到 GitHub Container Registry 与 Docker Hub 的 DevOps/MLOps 流程，随后给出部署到 AWS（Lambda/SAM、App Runner、Copilot、Elastic Beanstalk）、GCP（Cloud Run、App Engine、GKE）与 Azure App Services 的多目标部署食谱。部分章节标注为进行中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供预测 CLI（cli.py）与重训练 CLI（utilscli.py）两个命令行工具
- Flask 预测微服务支持本地运行与 Docker 容器化运行
- GitHub Actions 自动构建镜像并推送至 GHCR 与 Docker Hub
- 提供 AWS Lambda/SAM、App Runner、GCP Cloud Run 等多种部署食谱

## 适用场景

- 作为 MLOps 课程与书籍的动手练习起点
- 参考如何把 Flask 预测服务容器化并部署到 AWS/GCP/Azure
- 学习 GitHub Actions 自动构建与推送容器镜像的配置

## 场景标签

`教程课程` `MLOps` · 领域:学习与行业

## 证据(README 行号)

> L4: # Python MLOps Cookbook
> L103: With the project using DevOps/MLOps best practices including linting, testing, and deployment, this project can be
> L202: **Learn MLOps end to end:** Machine Learning with Databricks and MLflow (Coursera) · MLOps specialization, Duke (C

## 星数曲线

```mermaid
xychart-beta
    title "noahgift/Python-MLOps-Cookbook 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-25"]
    y-axis "stars" 438 --> 441
    line [439, 440, 440]
```

2026-11-26 439 → 2026-12-25 440（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `494893f6d875` · [字段定义](../../DATASET.md)*
