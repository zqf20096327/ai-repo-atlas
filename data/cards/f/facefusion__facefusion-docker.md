# facefusion/facefusion-docker

⭐ 560 · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/facefusion/facefusion-docker) · [官网](https://facefusion.io) · 组织维护

**FaceFusion 人脸换脸/口型同步平台的 Docker 部署镜像**

facefusion-docker 提供 FaceFusion 平台的容器化分发：通过 docker compose 分别启动 CPU、CUDA、TensorRT、ROCm 四种配置的容器，各容器在固定端口提供 Web 界面访问。安装路径为 git clone 本仓库后按硬件选择 compose 文件运行，文档指向主项目页面。README 未展开具体人脸处理功能细节，需查阅上游文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CPU/CUDA/TensorRT/ROCm 四种 docker compose 配置
- 容器内置 Web 界面（localhost 各端口）
- git clone + docker compose 即可运行

## 适用场景

- 用 Docker 容器方式部署 FaceFusion 人脸处理平台
- 在 NVIDIA GPU 环境下以 CUDA/TensorRT 容器运行
- 在 AMD ROCm 环境下运行人脸换脸与口型同步功能

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: > Industry leading face manipulation platform.
> L20: Run the `CPU` container:
> L26: Run the `CUDA` container:

## 星数曲线

```mermaid
xychart-beta
    title "facefusion/facefusion-docker 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-16", "2026-12-18"]
    y-axis "stars" 557 --> 561
    line [560, 559, 558, 559, 560, 559, 560, 560]
```

2026-11-18 560 → 2026-12-18 560（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `dcfb9a0f21c9` · [字段定义](../../DATASET.md)*
