# fixed-42/comfyui-sameface

⭐ 15 · Python · NOASSERTION · 推送 2026-11-21 · [GitHub](https://github.com/fixed-42/comfyui-sameface) · 个人维护

**量化并修复图像编辑引起人脸几何漂移的 ComfyUI 节点**

一组 ComfyUI 自定义节点：用 Grounding DINO+SAM 2.1 生成人脸掩码，在掩码内以 RAFT 光流（两次配准、前后向校验）建立密集对应点，拟合相似/仿射变换去除整体姿态，剩余残差即以人脸尺寸百分比表示的漂移；修复通过平滑薄板样条变形将点移回。节点可测量、修复、可视化漂移分布。全部模型开放权重、本地运行，首次使用自动下载约 1.8 GB，峰值显存约 3.2 GiB；测量仅针对几何形状，不判断两张脸是否相似。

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

- RAFT 两遍光流 + 前后向校验测点漂移，噪声底 0.01% 人脸尺寸
- Grounding DINO 与 SAM 2.1 生成面/头掩码，可接入外部掩码节点
- 薄板样条修复（framing=after/before 两种构图保留模式）
- 提供 8 个节点：测量、修复、滑块对比、漂移热图、直方图、分区统计

## 适用场景

- 量化 AI 图像编辑/修复前后人脸几何被改变了多少
- 在 ComfyUI 工作流中自动把编辑造成的五官位移拉回
- 对上色、老照片修复类流程做形状一致性检查

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: ComfyUI nodes that measure the geometric drift of a face between a source image
> L10: models are open weights and run locally.
> L146: |SameFace Simple|measure and repair at defaults in one node; figures shown on the node|

## 星数曲线

```mermaid
xychart-beta
    title "fixed-42/comfyui-sameface 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-06", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ef8e9c80bdf1` · [字段定义](../../DATASET.md)*
