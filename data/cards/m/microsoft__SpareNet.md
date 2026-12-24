# microsoft/SpareNet

⭐ 152 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/SpareNet) · [官网](https://arxiv.org/abs/2103.02535) · 组织维护

**点云补全模型 SpareNet 的 PyTorch 官方实现（CVPR 2021）**

SpareNet 是 CVPR 2021 论文的 PyTorch 实现，针对点云补全任务：生成器采用 channel-attentive EdgeConv 与借鉴 StyleGAN 的风格码调制折叠机制，并通过可微渲染器将补全点投影为深度图进行对抗训练，以弥补 Chamfer/EMD 监督对感知质量的不足。仓库提供 ShapeNet（16384 点）与 KITTI 数据集接入流程、多个预训练模型推理脚本、训练脚本、可微渲染器用法与 FPD 评估。安装依赖 conda、torch≥2.6 及 CUDA 扩展编译，checkpoint 与 YAML 格式有限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- channel-attentive EdgeConv 与风格码调制折叠的生成器结构
- 可微点渲染器：点云端到端渲染为 2D 深度图用于对抗训练
- 提供 SpareNet/PCN/GRNet/MSN 多个预训练模型推理脚本
- 支持 ShapeNet 与 KITTI 数据集及 FPD 评估

## 适用场景

- 复现或基于 SpareNet 做点云补全研究
- 用预训练模型对 ShapeNet/KITTI 部分点云做补全推理
- 使用可微渲染器将点云渲染为多视角深度图

## 场景标签

 · 领域:3D 视觉/点云补全

## 证据(README 行号)

> L3: An efficient PyTorch library for Point Cloud Completion.
> L10: >We proposed a novel Style-based Point Generator with Adversarial Rendering (SpareNet) for point cloud completion. 
> L99: ## Differentiable Renderer

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SpareNet 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 151 --> 153
    line [152, 152]
```

2026-12-23 152 → 2026-12-24 152（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `53506dd62fc5` · [字段定义](../../DATASET.md)*
