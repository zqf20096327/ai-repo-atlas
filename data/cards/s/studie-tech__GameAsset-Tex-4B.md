# studie-tech/GameAsset-Tex-4B

⭐ 23 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/studie-tech/GameAsset-Tex-4B) · [官网](https://www.gameasset.dev) · 组织维护

**给游戏开发者用的 2K 3D 网格贴图模型权重与 ComfyUI 节点包**

基于 Apache-2.0 的 FLUX.2-klein-base-4B 从头训练的 2K 3D 网格贴图权重，配合 drop-in ComfyUI 自定义节点与工作流使用：加载 .glb/.obj/.fbx 网格与参考图，生成多视图并烘焙为 2048x2048 UV 贴图。在 12GB 以上 NVIDIA GPU 的标准 ComfyUI 本地运行，提供 fp8/BF16 两种精度的 VRAM 配置表、可选 Triton FP8 内核，以及基于 DDP 的训练脚本。训练数据为 CC0-1.0 的 G-buffer-TexVerse（43,869 个物体）。开发者另在 gameasset.dev 提供托管 image-to-3D 流水线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Apache-2.0 权重 + MIT 代码，基于 CC0 数据集训练
- 12+ GB NVIDIA GPU（RTX 30/40/50）标准 ComfyUI 本地运行
- fp8 精度峰值 8.29 GB VRAM，BF16 峰值 11.90 GB
- 可选 Triton FP8/SageSLA 内核与 DDP 训练脚本

## 适用场景

- 为游戏资产生成 2K 网格贴图
- 在消费级 GPU 上本地跑 ComfyUI 贴图工作流
- 替换非商业许可的 9B 贴图 checkpoint 用于商业项目

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: Apache-2.0 2K 3D mesh texturing weights, drop-in ComfyUI custom node and workflow, optional FP8/SageSLA Triton kerne
> L11: Runs locally in standard ComfyUI on **any 12+ GB NVIDIA GPU (RTX 30, 40, and 50 series)**. No Blackwell GPU or cust
> L51: Open `comfyui/gameasset_tex_4b_workflow.json` in ComfyUI, point `UTXLoadMeshV2` to your `.glb`/`.obj`/`.fbx` mesh, 

## 星数曲线

```mermaid
xychart-beta
    title "studie-tech/GameAsset-Tex-4B 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 5 --> 24
    line [6, 15, 18, 21, 23, 23]
```

2026-12-24 6 → 2026-12-31 23（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `0e4b7af10e5e` · [字段定义](../../DATASET.md)*
