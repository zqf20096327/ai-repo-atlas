# yaoliliu/FreeFuse

⭐ 256 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/yaoliliu/FreeFuse) · [官网](https://future-item.github.io/FreeFuse/) · 组织维护

**训练无关的多主体 LoRA 融合推理库：免遮罩生成多主体图像**

围绕论文提出的 FreeFuse 方法实现：在推理阶段通过自适应 token 级路由（FreeFuseAttn），利用 flow matching 模型的语义对齐将各主体 LoRA 输出限定到对应空间区域，实现多主体文本到图像生成中的 LoRA 自动融合；无需额外训练、模型修改或用户手绘遮罩，只需提供主体激活词。支持 ComfyUI 节点安装与 diffusers 源码运行，覆盖 Flux、SDXL、Z-Image-turbo、FLUX.2-klein、Krea2 等模型，并提供 ControlNet/IPAdapter/Redux 组合与量化选项以降低显存占用。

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

- 推理期 Adaptive Token-Level Routing 实现免训练多 LoRA 融合
- ComfyUI 节点（comfy node install freefuse）与 diffusers 两种使用路径
- 支持 ControlNet/IPAdapter/Redux 组合及文本到音视频的 MiniMax H3 工作流
- 提供量化开关以降低 VRAM 占用

## 适用场景

- 多个角色 LoRA 合成到同一张图像且不互相串特征
- 在 ComfyUI 现有工作流中免遮罩做多主体生成
- 复现论文中 Flux/SDXL/Z-Image 上的多主体对比实验

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L27: This paper proposes **FreeFuse**, a training-free framework for multi-subject text-to-image generation through auto
> L56: comfy node install freefuse
> L79: python main_freefuse_flux.py

## 星数曲线

```mermaid
xychart-beta
    title "yaoliliu/FreeFuse 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-23", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 250 --> 257
    line [251, 252, 251, 253, 254, 255, 256, 256]
```

2026-12-02 251 → 2027-01-01 256（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `35fedd1ff5fb` · [字段定义](../../DATASET.md)*
