# facefusion/facefusion-docker

⭐ 559 · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/facefusion/facefusion-docker) · [官网](https://facefusion.io) · 组织维护

**FaceFusion 人脸操作平台的 Docker 封装：换脸与口型同步**

将 FaceFusion（人脸操作平台）以 Docker Compose 形式交付：克隆仓库后可选择 CPU、CUDA、TensorRT、ROCm 四种容器配置启动，Web 界面分别映射到 localhost 的 7865/7870/7875/7880 端口。README 本身仅覆盖容器构建与运行步骤，平台功能细节需查阅外部文档；适合希望以容器方式部署、避免本地配置环境的用户。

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

- 提供 CPU/CUDA/TensorRT/ROCm 四种 docker compose 容器配置
- 每个容器提供独立 Web 界面端口（7865/7870/7875/7880）
- 通过 git clone 获取 compose 文件即可启动

## 适用场景

- 在容器中运行 FaceFusion 的人脸换脸与口型同步功能
- 在无 NVIDIA GPU 的机器上用 CPU 容器运行
- 在 AMD GPU 环境通过 ROCm 容器运行

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L1: FaceFusion Docker
> L3: > Industry leading face manipulation platform.
> L23: docker compose -f docker-compose.cpu.yml up

## 星数曲线

```mermaid
xychart-beta
    title "facefusion/facefusion-docker 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 557 --> 561
    line [559, 558, 559, 560, 559, 560, 559, 559]
```

2026-11-21 559 → 2026-12-21 559（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9a0b98086216` · [字段定义](../../DATASET.md)*
