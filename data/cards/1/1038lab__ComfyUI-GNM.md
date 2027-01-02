# 1038lab/ComfyUI-GNM

⭐ 70 · Python · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/1038lab/ComfyUI-GNM) · 组织维护 · 中文 README

**ComfyUI 节点套件：把 Google GNM v4 引入 3D 面部捕捉与动捕工作流**

以 ComfyUI 自定义节点形式封装 Google GNM v4，提供 5 个节点：3D 头部与 383 维表情捕捉、全身+面部组合捕捉、动作重定向与身份替换、GPU UV 纹理烘焙、零重拟合多通道渲染，以及 .gnm.npz 数据缓存。运行时为 ComfyUI 内置 PyTorch 环境的纯 PyTorch GPU 执行器，无需 JAX/TensorFlow 或独立虚拟环境。模型权重首次使用时自动下载，也支持手动放置以适配受限网络环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 PyTorch GPU 执行器运行 .tflite 预测器，无需 JAX/TensorFlow 环境
- 729 点面部关键点与 383 维表情（含 32 舌维度）捕捉
- 12 种渲染风格，含 ControlNet 可用的 normals 与 depth 输出
- GNM Data Cache 节点支持 save/load .gnm.npz 归档

## 适用场景

- 从驱动视频生成 3D 面部/表情引导视频供视频生成模型使用
- 把驱动视频的表情与头部动作迁移到目标人像上
- 从单张照片或多视角视频烘焙 UV 皮肤纹理
- 在拥挤场景中锁定单人并裁出头部叠加层

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L12: **ComfyUI-GNM** brings **Google GNM v4** (Generative Anthropometric Model) natively into ComfyUI for high-precision
> L16: Built for modern AI video motion control and portrait animation workflows (**MiniMax H3 FaceMotion**, Wan, Kling, H
> L64: ### 1. `GNM` (`AILab_GNM_Capture`)

## 星数曲线

```mermaid
xychart-beta
    title "1038lab/ComfyUI-GNM 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 46 --> 72
    line [48, 61, 70, 70]
```

2026-12-30 48 → 2027-01-02 70（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e0ad13f485a7` · [字段定义](../../DATASET.md)*
