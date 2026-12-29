# b-data/jupyterlab-julia-docker-stack

⭐ 16 · Dockerfile · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/b-data/jupyterlab-julia-docker-stack) · [官网](https://gitlab.com/b-data/jupyterlab/julia/docker-stack) · 组织维护

**多架构 JupyterLab Julia Docker 镜像栈，供数据/技术计算环境部署**

b-data 维护的 JupyterLab Julia Docker 镜像集，支持 linux/amd64 与 linux/arm64/v8 双架构，提供 base、ver、pubtools 等镜像及 root/devtools/docker 等子标签。镜像内置 JupyterLab、code-server（浏览器版 Code - OSS）、Git/Git LFS、Julia、Python、Pandoc、Quarto、TinyTeX、Zsh 等工具，并预装一组 code-server 扩展。README 覆盖镜像构建、容器运行（docker/podman/Docker Desktop）、Pluto 与 marimo 集成；CUDA 加速版本在独立仓库中提供。Julia 版本 ≥1.7.3 的镜像被视为稳定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多架构镜像：linux/amd64 与 linux/arm64/v8，可运行于 Apple M 系列
- 内置 code-server（浏览器中的 Code - OSS）与 JupyterLab 双 IDE
- 提供 root/devtools/docker 多种子标签变体
- 支持 Podman rootless 模式运行（1.9.4+）

## 适用场景

- 为 Julia 技术计算搭建开箱即用的 JupyterLab 环境
- 在 Apple Silicon 等 ARM 设备上通过 Docker 运行 Julia 开发环境
- 通过 Pluto 或 marimo 笔记本扩展 JupyterLab 工作流

## 场景标签

 · 领域:开发环境/数据科学基础设施

## 证据(README 行号)

> L29: * **JupyterLab**: A web-based interactive development environment for Jupyter
> L36:  * **Julia**: A high-level, high-performance dynamic language for technical
> L283: * jupyter/docker-stacks

## 星数曲线

```mermaid
xychart-beta
    title "b-data/jupyterlab-julia-docker-stack 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-11-30 15 → 2026-12-29 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `75b97de7e0df` · [字段定义](../../DATASET.md)*
