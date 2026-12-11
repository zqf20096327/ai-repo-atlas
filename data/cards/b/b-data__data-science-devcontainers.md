# b-data/data-science-devcontainers

⭐ 41 · Dockerfile · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/b-data/data-science-devcontainers) · 组织维护

**为数据科学团队提供多架构 GPU 加速的 Dev Containers 开发环境**

b-data GmbH 维护的一组 Data Science 开发容器，覆盖 Julia、Python、R、MAX/Mojo 四类基础镜像，支持 linux/amd64 与 linux/arm64/v8 双架构；GPU 加速变体基于 NVIDIA CUDA runtime 镜像构建。预装 JupyterLab、Git/Git LFS、Pandoc、Quarto、TinyTeX、QGIS 等工具与一批 VS Code 扩展，通过 GitHub Codespaces 或本地 Docker/Podman 配合 Dev Containers 命令使用，主目录与工作区数据持久化。CUDA 变体额外要求 NVIDIA GPU、Linux 驱动与 NVIDIA Container Toolkit；Codespaces 机型暂无 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 R/Python/Julia/MAX/Mojo 的多架构（amd64/arm64）dev container 镜像
- GPU 加速变体基于 NVIDIA CUDA runtime 镜像，宿主机仅需驱动无需安装 CUDA toolkit
- 预装 JupyterLab、Git LFS、Quarto、QGIS/GRASS GIS/SAGA GIS 及配置好的 VS Code 扩展
- 支持 GitHub Codespaces 与本地 Docker/Podman 两种使用方式，数据卷持久化

## 适用场景

- 为 R/Python/Julia 数据科学项目配置统一可复现的开发容器
- 在 Apple M 系列设备上运行 arm64 数据科学开发环境
- 在 CUDA 环境下开展需要 GPU 的数据科学工作
- 通过 Codespaces 在浏览器中直接使用 JupyterLab 开发环境

## 场景标签

 · 领域:开发工具/数据科学环境

## 证据(README 行号)

> L5: (GPU accelerated) Multi-arch (`linux/amd64`, `linux/arm64/v8`) Data Science
> L125: Dev containers require either Docker or Podman[^2] to be installed. CUDA-based
> L277: * rocker-org/devcontainer-images

## 星数曲线

```mermaid
xychart-beta
    title "b-data/data-science-devcontainers 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-12 41 → 2026-12-11 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5dc23e0a9787` · [字段定义](../../DATASET.md)*
