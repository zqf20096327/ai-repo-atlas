# alvertogit/deeplearning_flask

⭐ 21 · Jupyter Notebook · 推送 2026-12-20 · [GitHub](https://github.com/alvertogit/deeplearning_flask) · 个人维护

**演示用 MNIST 手写数字识别模型以 Flask 微服务部署的示例工程**

一个技能演示型仓库：在 Jupyter Notebook 中定义并训练 MNIST 手写数字识别的 Keras/TensorFlow 模型，随后以 Flask 微服务形式部署，通过 REST API 接收图片并返回预测结果。部署采用 Docker Compose 编排两个容器（NGINX 反向代理 + Flask/Gunicorn），并使用 GitHub Actions 在每次 push 与 pull request 时自动运行 pytest 测试实现 CI/CD。开发环境基于 uv 管理虚拟环境，包含 Ruff 代码检查与 pre-commit 配置。适合作为深度学习模型工程化部署的参考实现。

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

- Jupyter Notebook 训练的 MNIST Keras 模型经 REST API 提供预测服务
- Docker Compose 编排 NGINX 与 Flask/Gunicorn 双容器架构
- GitHub Actions 实现自动化 CI/CD 测试工作流
- uv 管理虚拟环境，含 Ruff lint 与 pre-commit 配置

## 适用场景

- 学习如何将训练好的深度学习模型部署为 Flask 微服务
- 搭建带 NGINX 反向代理的 REST API 预测服务
- 参考 Docker Compose 多容器项目的 CI/CD 实践

## 场景标签

 · 领域:机器学习工程/部署示例

## 证据(README 行号)

> L3: This repository stores a test to demonstrate skills mainly with [Python], [Keras], [Flask], [Docker], [Jupyter Noteb
> L9: The goal is to deploy on [Flask] a [Deep Learning] model as a microservice. The model is used to predict handwritten

## 星数曲线

```mermaid
xychart-beta
    title "alvertogit/deeplearning_flask 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7e1002792a13` · [字段定义](../../DATASET.md)*
