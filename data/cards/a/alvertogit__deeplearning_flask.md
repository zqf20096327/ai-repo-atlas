# alvertogit/deeplearning_flask

⭐ 21 · Jupyter Notebook · 推送 2026-12-20 · [GitHub](https://github.com/alvertogit/deeplearning_flask) · 个人维护

**在 Flask 上以微服务部署手写数字识别模型的演示项目**

演示项目：在 Jupyter Notebook 中训练 Keras/TensorFlow 的 MNIST 手写数字识别模型，再以 Flask 微服务形式部署，通过 REST API 接收图片并返回预测结果。部署架构采用 Docker Compose 编排 NGINX 反向代理与 Flask/Gunicorn 两个容器；使用 pytest 和 curl 测试 API，GitHub Actions 实现每次 push 与 PR 的 CI/CD 流程，代码检查使用 Ruff。依赖通过 pyproject.toml 与 uv 配置虚拟环境。定位为技能展示用途（demonstrate skills）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Keras/TensorFlow MNIST 模型经 Jupyter Notebook 训练后以 Flask 微服务部署
- REST API 接收图片并返回预测结果（POST /api/predictlabel）
- Docker Compose 编排 NGINX + Gunicorn/Flask 双容器架构
- GitHub Actions CI/CD 与 pytest 自动化测试

## 适用场景

- 学习如何将训练好的深度学习模型部署为 REST API 微服务
- 参考 NGINX + Gunicorn + Flask 的 Docker Compose 架构配置
- 搭建带 CI/CD 流程的模型服务示例工程

## 场景标签

`推理引擎` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L9: The goal is to deploy on [Flask] a [Deep Learning] model as a microservice. The model is used to predict handwritten
> L22: - [Keras] ([TensorFlow] built-in): a high-level neural networks API, written in [Python] and capable of running on 
> L53: The architecture created with [Docker Compose] uses two different [Docker] containers for:

## 星数曲线

```mermaid
xychart-beta
    title "alvertogit/deeplearning_flask 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-24 21 → 2026-12-23 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b479189598c2` · [字段定义](../../DATASET.md)*
