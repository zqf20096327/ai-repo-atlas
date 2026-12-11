# runpod/serverless-workers

⭐ 62 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/runpod/serverless-workers) · [官网](https://github.com/runpod-workers) · 组织维护

**RunPod 官方 Serverless Worker 容器集合（已归档）**

RunPod 提供的官方 Serverless Worker 集合，将 Stable Diffusion v1/v2、DreamBooth、Anything v3/v4、Openjourney、Whisper 等模型打包为 Docker 容器镜像发布于 Docker Hub，作为 RunPod Endpoint 运行。各 Worker 使用 RunPod Python 包实现工作函数，并参考 Cog 包构建容器。重要提示：该仓库将被归档，各 Worker 已拆分至独立仓库 runpod-workers 以便维护与部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打包 Stable Diffusion、DreamBooth、Anything、Openjourney、Whisper 等模型为 Serverless 容器
- Worker 基于 RunPod Python 包实现
- 容器构建参考 Cog 包
- 各 Worker 已迁移至独立仓库 runpod-workers

## 适用场景

- 在 RunPod Endpoint 上以 Serverless 方式运行图像生成或语音转录模型
- 查找 RunPod 官方 Worker 的 Docker Hub 镜像位置

## 场景标签

`图像生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5: **IMPORTANT UPDATE: This repository will be archived and replaced by runpod-workers. We have split each worker into 
> L13: All the workers us the Runpod Python Package to implement the work functions.

## 星数曲线

```mermaid
xychart-beta
    title "runpod/serverless-workers 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-10", "2026-12-11"]
    y-axis "stars" 61 --> 64
    line [63, 62, 62]
```

2026-11-12 63 → 2026-12-11 62（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b13a99bf4700` · [字段定义](../../DATASET.md)*
