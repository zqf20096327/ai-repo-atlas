# theCosmicCrafter/ComfyUI-Poser3D

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/theCosmicCrafter/ComfyUI-Poser3D) · 个人维护

**ComfyUI 内嵌多角色 3D 摆姿编辑器，生成相机对齐姿态控制图**

以 ComfyUI 自定义节点形式提供，将 3D 场景布局转换为 OpenPose、深度、法线、着色网格、color-ID、遮罩、关键点等相机对齐控制输出，供图像生成工作流使用。用户在内嵌 WebGL 编辑器中摆放 0–4 个内置人体模型或加载 GLB/GLTF，直接投影精确关键点而非依赖姿态检测器反推。安装方式为复制到 custom_nodes 目录，无需单独 Python 包；后端工作流模板依赖外部模型与第三方节点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 0–4 个内置人体模型或自定义 GLB/GLTF 角色同画布摆姿
- 生成相机对齐的 OpenPose/深度/法线/遮罩/color-ID 等多种控制输出
- 每个角色输出独立 OpenPose 人物与对象遮罩
- 工作流状态序列化进 ComfyUI workflow 并在重载时恢复

## 适用场景

- 在 ControlNet 图像生成前精确控制多角色数量、位置、朝向与姿态
- 遮挡或拥挤场景下替代姿态检测器生成控制图
- 为区域提示/逐角色 inpainting 提供对象遮罩

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **3D Poser** is a multi-character 3D posing editor embedded directly in ComfyUI. It turns exact 3D scene layout into
> L34: - The native Krea pose-control path uses normal ComfyUI model/memory management and the normal `KSampler` rather th
> L75: - A current ComfyUI build with V3 node API support (`io.ComfyNode` / `comfy_entrypoint`)

## 星数曲线

```mermaid
xychart-beta
    title "theCosmicCrafter/ComfyUI-Poser3D 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 11 --> 20
    line [12, 19]
```

2026-12-20 12 → 2026-12-21 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ba5ed3eea61e` · [字段定义](../../DATASET.md)*
