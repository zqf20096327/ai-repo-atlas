# fastai/docker-containers

⭐ 183 · Shell · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/fastai/docker-containers) · [官网](https://hub.docker.com/u/fastai) · 组织维护

**为 fastai 持续集成构建的 Docker 镜像集合**

本仓库按 workflow 文件中定义的周期性计划，构建 fastai 持续集成（CI）所使用的多种 Docker 镜像。镜像面向需要可复现性的测试场景，使用前须先安装 Docker，并假定使用者对 Docker 有一定了解。仓库还附带运行容器的操作提示，包括用 docker ps 查找容器 ID 并用 docker commit 保存容器状态、用 -v 参数挂载本地目录以在容器退出后访问生成的文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 workflow 定义的周期性计划自动构建 fastai CI 用 Docker 镜像
- 面向需要可复现性的测试场景
- 提供 docker commit 保存容器状态与 -v 挂载本地目录等使用提示

## 适用场景

- 为 fastai 搭建可复现的持续集成测试环境
- 需要固定依赖环境运行 fastai 测试时使用镜像
- 学习 Docker 容器状态保存与目录挂载的用法

## 场景标签

 · 领域:机器学习/开发运维工具

## 证据(README 行号)

> L5: This repository builds various docker images used for continuous integration for fastai on a recurring schedule defi
> L7: These Docker containers are useful for testing scenarios that require reproducibility. Some familiarity with Docker 

## 星数曲线

```mermaid
xychart-beta
    title "fastai/docker-containers 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-24", "2026-12-25"]
    y-axis "stars" 181 --> 184
    line [182, 183, 183]
```

2026-12-02 182 → 2026-12-25 183（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `d1c9ae4fd9d6` · [字段定义](../../DATASET.md)*
