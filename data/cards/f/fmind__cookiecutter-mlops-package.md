# fmind/cookiecutter-mlops-package

⭐ 444 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/fmind/cookiecutter-mlops-package) · [官网](https://mlops-coding-course.fmind.dev/) · 个人维护

**MLOps 开发者的 Python 包与 Docker 项目脚手架模板**

Cookiecutter 模板，用于生成面向 MLOps 任务的 Python 包与 Docker 镜像项目。生成内容包括：mise 统一任务命令（install/format/check/test/build）、uv+Ruff+ty 工具链、安全扫描（pip-audit/gitleaks/Trivy/hadolint）、pytest 套件、MLflow 跟踪与模型注册（SQLite 后端）、多阶段非 root Docker 镜像，以及 GitHub Actions 的 CI/CD 与每周安全扫描工作流。适用对象为需要搭建 MLOps 代码库的开发者；生成的 CLI 仅为脚手架，数据加载、训练与部署逻辑需自行实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- mise 定义统一任务命令，Git hooks、CI 与本地使用同一命令集
- 生成项目内置 MLflow 跟踪与模型注册（SQLite 后端）
- 自带多阶段非 root Docker 镜像与 GitHub Actions CI/CD 工作流
- 通过 bake 测试验证生成项目：格式、检查、测试、构建、Docker 镜像与 MLflow CLI 调用

## 适用场景

- 为新的 MLOps 项目快速生成带 CI/CD 的 Python 包骨架
- 在 Kubernetes/Vertex AI/Databricks/Azure ML/SageMaker 等平台上集成统一的包与镜像构建流程
- 团队需要统一的安全扫描与代码检查门禁

## 场景标签

`代码生成` `MLOps` · 领域:编码与开发

## 证据(README 行号)

> L7: The template provides a robust foundation for building, testing, packaging, and deploying Python packages and Docker
> L20: This template equips you with the essentials for creating, testing, and packaging your AI/ML code, providing a soli
> L30: - **MLflow on a real store**: tracking and the model registry use a SQLite database (`sqlite:///mlflow.db`), the SQ

## 星数曲线

```mermaid
xychart-beta
    title "fmind/cookiecutter-mlops-package 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-28", "2026-11-30"]
    y-axis "stars" 441 --> 445
    line [442, 443, 442, 443, 444, 443, 444, 444]
```

2026-10-28 442 → 2026-11-30 444（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `b993315900aa` · [字段定义](../../DATASET.md)*
