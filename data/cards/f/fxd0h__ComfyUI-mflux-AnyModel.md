# fxd0h/ComfyUI-mflux-AnyModel

⭐ 19 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/fxd0h/ComfyUI-mflux-AnyModel) · 个人维护

**在 Apple Silicon 的 ComfyUI 中运行 mflux 系列图像生成模型**

ComfyUI 自定义节点包，通过一对加载器/采样器节点在 Apple Silicon（MLX/Metal）上运行 mflux 支持的多个图像生成与编辑模型家族。核心机制是能力注册表：加载时通过内省模型的 generate_image 签名构建 CapabilityProfile，采样器只转发该模型实际接受的参数，被忽略的参数以提示方式丢弃。支持文本生成图像、图像条件生成（edit/fill/depth/redux/controlnet）、LoRA 链式加载、流式预览与中途取消；附带 DepthPro 深度图、ADE20K 区域分割、FIBO-vlm 本地提示词生成及 SeedVR2 放大节点，并提供室内设计改造示例工作流。要求 Apple Silicon 与 ComfyUI，无 CUDA 路径。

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

- 能力注册表按模型内省签名，仅转发有效参数并以提示说明丢弃项
- 单一加载器/采样器接口驱动多模型家族（含文生图与编辑变体）
- 图像随去噪流式进入节点，进度条与 Cancel 中途生效
- 附带 DepthPro 深度图、区域分割、本地 VLM 提示词与 SeedVR2 放大节点

## 适用场景

- 在 Mac 上通过 ComfyUI 工作流生成图像
- 对房间照片做保持几何结构的重装修/换家具编辑
- 用参考图做 Redux 风格迁移或 LoRA 组合
- 对指定区域（如地板）做局部重绘并锁定门窗

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Run any mflux model inside ComfyUI on Apple
> L10: The node is built around a **capability registry**: for the selected model it
> L16: It behaves like a native ComfyUI node while it runs: the image **streams into the node

## 星数曲线

```mermaid
xychart-beta
    title "fxd0h/ComfyUI-mflux-AnyModel 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-25"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-26 18 → 2026-12-25 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `bdade3f10dfd` · [字段定义](../../DATASET.md)*
