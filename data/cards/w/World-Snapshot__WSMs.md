# World-Snapshot/WSMs

⭐ 36 · Jupyter Notebook · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/World-Snapshot/WSMs) · [官网](https://world-snapshot.github.io/WSMs/) · 组织维护

**统一上千视觉任务的生成式世界模型 WSM 及训练/推理代码**

World Snapshot Models 的官方实现仓库：以图像生成形式统一视觉任务，官方在单一生成模型中验证 1,148 个任务，骨干采用 Apache 2.0 许可的 FLUX.2 Klein 4B，通过 TunnelingNet 技术为每个任务学习可独立注册的紧凑路径。WSG 格式将 RGB、几何、运动、物理、材质、语义、音频等编码为 256 通道图像。提供 pip 安装、Quickstart notebook、训练脚本与自定义 Channel Head 训练流程，模型与训练材料托管于 Hugging Face。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一生成模型验证 1,148 个视觉任务，每个任务路径仅 12.51M 参数
- WSG 格式将多模态信息编码为统一 256 通道图像
- TunnelingNet 任务路径可独立训练、并行注册、灵活增删
- 开源数据、训练状态、优化器与训练日志

## 适用场景

- 用统一模型执行法线估计、条件控制、文本引导生成等视觉任务
- 基于对齐数据训练自定义任务通道
- 复现或继续训练已发布的任务路径

## 场景标签

`图像生成` `图像视频处理` `多模态` `微调` · 领域:内容生成

## 证据(README 行号)

> L18: World Snapshot Models (WSMs) are an ideal world model designed to **unify, expand, and ultimately transcend Compute
> L45: WSM v1 is the first large-scale implementation of the Unified Law for Visual Tasks. The method can unify thousands 
> L103: For inference, use the unified single-model release. `WSMPipeline` reads its

## 星数曲线

```mermaid
xychart-beta
    title "World-Snapshot/WSMs 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-19", "2026-12-22"]
    y-axis "stars" 24 --> 37
    line [25, 26, 27, 31, 32, 33, 35, 36, 36]
```

2026-11-27 25 → 2026-12-22 36（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b141a62eb71c` · [字段定义](../../DATASET.md)*
