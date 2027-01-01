# sinfallas/comfy-ui-docker

⭐ 12 · Dockerfile · GPL-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/sinfallas/comfy-ui-docker) · [官网](https://hub.docker.com/r/sinfallas/comfyui) · 个人维护

**非官方 ComfyUI 的 Docker 镜像，按 GPU 类型提供变体**

将节点式图像生成工具 ComfyUI 封装为 Docker 镜像，提供 nvidia、amd、intel 三类 GPU 对应的镜像标签（共 6 个变体），标签与 ComfyUI 发布版本对应。使用 docker-compose.yml 运行，镜像发布在 Docker Hub；源码提供基于 Docker Buildx Bake 的并行构建脚本，可一键构建并推送全部变体或在本地构建单个变体。适用于需要以容器方式部署 ComfyUI 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- nvidia/amd/intel 三类 GPU 共 6 个镜像变体
- TAG 对应 ComfyUI 发布版本
- docker-compose.yml 一键运行
- Buildx Bake 并行构建全部变体的脚本

## 适用场景

- 在容器环境中部署 ComfyUI
- 按本机 GPU 类型选择对应镜像运行图像生成服务
- 批量构建多 GPU 变体镜像

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # unofficial comfy-ui docker image
> L5: The TAG corresponds to the release version of comfy-ui and the GPU (nvidia,amd,intel)
> L7: To run use the **docker-compose.yml** file

## 星数曲线

```mermaid
xychart-beta
    title "sinfallas/comfy-ui-docker 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-03 12 → 2027-01-01 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e6a83fad34ed` · [字段定义](../../DATASET.md)*
