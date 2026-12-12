# b-data/jupyterlab-r-docker-stack

⭐ 36 · Dockerfile · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/b-data/jupyterlab-r-docker-stack) · [官网](https://gitlab.com/b-data/jupyterlab/r-project/docker-stack) · 组织维护

**面向 R 用户的 JupyterLab 多架构 Docker 镜像栈**

提供一组多架构（linux/amd64、linux/arm64/v8）JupyterLab R Docker 镜像，按 base→tidyverse→verse→geospatial→qgisprocess 构建链分层，镜像内置 code-server、RStudio、Git/Git LFS、Quarto、TinyTeX、QGIS 等工具；另有 CUDA 基础的 GPU 加速镜像变体。目标用户是需要容器化 R 开发环境的数据科学工作者。安装依赖 Docker，可自建镜像或从项目 GitLab Container Registry 拉取运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多架构镜像支持 linux/amd64 与 linux/arm64/v8，可运行于 Apple M 系列
- 五层镜像构建链：base→tidyverse→verse→geospatial→qgisprocess
- 镜像内置 code-server（浏览器版 Code - OSS）与 RStudio 双 IDE
- 提供 root/devtools/docker 等多种 subtag 变体与 Podman rootless 运行方式

## 适用场景

- 用 Docker 快速获得带 tidyverse/geospatial 工具链的 JupyterLab 环境
- 在 Apple Silicon 或 ARM 设备上运行容器化 R 开发环境
- 需要浏览器内 code-server 与 RStudio 并存的数据科学工作台

## 场景标签

 · 领域:开发环境/数据科学工具链

## 证据(README 行号)

> L8: Multi-arch (`linux/amd64`, `linux/arm64/v8`) docker images:
> L33: * **JupyterLab**: A web-based interactive development environment for Jupyter
> L283: * jupyter/docker-stacks

## 星数曲线

```mermaid
xychart-beta
    title "b-data/jupyterlab-r-docker-stack 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-13 36 → 2026-12-12 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `f564eddfb34d` · [字段定义](../../DATASET.md)*
