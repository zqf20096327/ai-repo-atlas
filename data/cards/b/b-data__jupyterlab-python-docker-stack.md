# b-data/jupyterlab-python-docker-stack

⭐ 41 · Dockerfile · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/b-data/jupyterlab-python-docker-stack) · [官网](https://gitlab.com/b-data/jupyterlab/python/docker-stack) · 组织维护

**多架构 JupyterLab Python Docker 镜像：开箱即用的数据科学环境**

b-data 维护的多架构（linux/amd64、linux/arm64/v8）JupyterLab Python Docker 镜像集合，含 base 与 scipy 两个构建链。镜像内预装 JupyterLab、code-server（浏览器版 Code-OSS）、Git/Git LFS、Neovim、Pandoc、Quarto、TinyTeX 与 Zsh，并为 code-server 预配置约 20 个扩展；通过多个 subtag 变体提供 root 运行、devtools、docker CLI 等组合。需先安装 Docker，支持自建镜像或直接拉取 GitLab Container Registry 运行，另支持 Podman rootless 模式。GPU 加速版本在单独的 CUDA-based 镜像栈中提供。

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

- 多架构镜像：linux/amd64 与 linux/arm64/v8，可运行于 Apple M 系列（Docker Desktop）
- 镜像内同时提供 JupyterLab 与浏览器版 code-server 双 IDE
- base/scipy 构建链，scipy 版额外含 Quarto 与 TinyTeX
- 多 subtag 变体：root、devtools、docker CLI（buildx/compose 等）

## 适用场景

- 快速启动一个预配置好的 Python/JupyterLab 数据科学容器环境
- 在 Apple Silicon（arm64）机器上运行 JupyterLab 开发环境
- 需要浏览器内 VS Code（code-server）配合 Notebook 的开发场景
- 在容器内构建/测试 Docker 镜像（docker subtag 变体）

## 场景标签

 · 领域:开发环境/容器化工具

## 证据(README 行号)

> L3: |See the CUDA-based JupyterLab Python docker stack for GPU accelerated docker images.|
> L266: 1. Multi-arch: `linux/amd64`, `linux/arm64/v8`
> L275: 1. Just Python – no Conda /

## 星数曲线

```mermaid
xychart-beta
    title "b-data/jupyterlab-python-docker-stack 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-24 41 → 2026-12-23 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `d211d4d0c01e` · [字段定义](../../DATASET.md)*
