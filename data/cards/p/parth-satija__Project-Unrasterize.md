# parth-satija/Project-Unrasterize

⭐ 8 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/parth-satija/Project-Unrasterize) · 个人维护

**从多视角渲染训练小型神经网络做 3D 物体任意视角合成**

一个进行中的神经视图合成研究项目：用 Blender 渲染资产的多视角 RGB/法线/深度/掩码/位姿数据，经校验校准后存入 GPU 缓存，以 PyTorch 训练三种架构（Impostor、Texture+Geometry、作为主要研究方向的 Signature 模型），输出新相机视角的 G-buffer。推理侧由 Rust + TensorRT + CUDA 运行时承载，含 GUI 查看器、ONNX 导出与 CUDA 内核，并有 Python/PyTorch 与 Rust 实现的一致性校验。签名模型尚无 checkpoint，多数组件标记为 WIP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 三种神经架构：Impostor（U-Net 融合 warp 视图）、Texture+Geometry、signature-only 的 Compositor
- Rust + TensorRT + CUDA 推理运行时，含 GUI 查看器与 CUDA 内核，附 parity 测试
- 数据流水线：Blender 多视角渲染、每资产校准（尺度 R、法线空间、紧致裁剪）与 .gzc GPU 缓存
- 整个训练步捕获为两个 CUDA graph 加速

## 适用场景

- 无需网格与纹理，从任意相机方向渲染 3D 物体
- 复现神经视图合成训练与 TensorRT 推理实验
- 研究从 warp 基线到 signature-only 模型的对比

## 场景标签

 · 领域:3D 神经渲染/计算机视觉研究

## 证据(README 行号)

> L3: Train small neural networks that render a 3D object **from any camera direction without a mesh, a texture or a raste
> L4: and run them live on a GPU with a Rust + TensorRT + CUDA engine.
> L9: > **Primary research direction: the asset-signature model** (`train_neural_texture_geometry_signature.py`, section 6

## 星数曲线

```mermaid
xychart-beta
    title "parth-satija/Project-Unrasterize 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-09", "2026-12-30"]
    y-axis "stars" 4 --> 9
    line [5, 6, 8, 8]
```

2026-12-01 5 → 2026-12-30 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `a9b8df6ad2ee` · [字段定义](../../DATASET.md)*
