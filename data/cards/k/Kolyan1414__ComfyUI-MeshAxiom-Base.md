# Kolyan1414/ComfyUI-MeshAxiom-Base

⭐ 12 · Python · 推送 2026-12-19 · [GitHub](https://github.com/Kolyan1414/ComfyUI-MeshAxiom-Base) · 个人维护

**ComfyUI 节点：单张图片生成指定面数的 3D 网格**

为 ComfyUI 提供运行 MeshAxiom-Base 模型的自定义节点包：从一张图片和目标面数生成三角网格，顶点置于稀疏八叉树上，再预测构成三角形的顶点。内置 Apache-2.0 的上游源码快照与 DINOv3 编码器配置，无需额外 Python 包或版本锁定；每个生成阶段在短生命周期子进程中运行，作业结束即释放 GPU。提供一键与分阶段示例工作流，输出 ComfyUI 原生 MESH 类型并附 JSON 运行报告；权重需从 Hugging Face 下载，显卡内存与面数预算相关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单图输入生成带目标面数（face_budget）的三角网格，输出原生 MESH 类型与 JSON 运行报告
- 每阶段在子进程中运行，作业结束即释放 GPU；30 分钟运行上限
- 提供 bf16 与 int8_convrot 两套预转换权重，含 8/12/16/24 GB 显卡的预算对照表
- 支持一键与 Vertex/Topology 分阶段两条工作流，阶段间经 sha 校验交接

## 适用场景

- 在 ComfyUI 中把一张物体照片转成可保存为 .glb 的 3D 网格
- 先预览顶点阶段脚手架再决定是否跑拓扑阶段以控制耗时
- 按显卡显存选择 bf16 或 int8 权重并设定面数预算

## 场景标签

 · 领域:3D 生成/图像转 3D

## 证据(README 行号)

> L15: **MeshAxiom-Base** generates a triangle mesh from one image and a target face count. It places vertices on a sparse
> L27: ComfyUI nodes that run MeshAxiom on a **stock ComfyUI install**: no extra Python packages, no
> L87: |**MeshAxiom Generate**|Image (plus an optional mask) → mesh, with everything on one node: model dropdowns (vertex/

## 星数曲线

```mermaid
xychart-beta
    title "Kolyan1414/ComfyUI-MeshAxiom-Base 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 7 --> 13
    line [8, 11, 12, 12]
```

2026-12-21 8 → 2026-12-25 12（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3604d5fd8d8e` · [字段定义](../../DATASET.md)*
