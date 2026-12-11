# b-data/jupyterlab-python-docker-stack

⭐ 41 · Dockerfile · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/b-data/jupyterlab-python-docker-stack) · [官网](https://gitlab.com/b-data/jupyterlab/python/docker-stack) · 组织维护

**多架构 GPU 加速 JupyterLab Python Docker 镜像集**

提供 linux/amd64 与 linux/arm64/v8 双架构的 JupyterLab Python Docker 镜像，含 base 与 scipy 两条构建链；镜像内预装 code-server、Git、Neovim、Pandoc、Quarto、TinyTeX、Zsh 等工具，并预配置数十个 code-server 扩展。README 说明通过 docker build 自行构建或从 GitLab Container Registry 拉取运行，另支持 Podman rootless 模式。另有基于 CUDA 的变体提供 GPU 加速。Python ≥3.10.5 的镜像标记为稳定。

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

- 多架构镜像：linux/amd64 与 linux/arm64/v8（支持 Apple M 系列）
- 镜像内集成 JupyterLab 与浏览器版 Code-OSS（code-server）
- 提供 CUDA-based GPU 加速镜像变体
- 支持 Podman rootless 运行及多个功能子标签（devtools/docker/root）

## 适用场景

- 搭建开箱即用的 Python 数据科学 JupyterLab 环境
- 在 Apple M 系列/arm64 机器上运行容器化开发环境
- 需要 GPU 加速的 JupyterLab 工作负载
- 需要 JupyterLab 与 code-server 双 IDE 的容器环境

## 场景标签

 · 领域:开发工具/容器化环境

## 证据(README 行号)

> L6: # JupyterLab Python docker stack
> L8: Multi-arch (`linux/amd64`, `linux/arm64/v8`) docker images:
> L26: * **JupyterLab**: A web-based interactive development environment for Jupyter
> L270:  :information_source: CUDA-based images use Ubuntu.

## 星数曲线

```mermaid
xychart-beta
    title "b-data/jupyterlab-python-docker-stack 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-12 41 → 2026-12-11 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `378f5272753c` · [字段定义](../../DATASET.md)*
