# TheGhostOfSmittyWerbenjagermanjensen/ComfyUI-Region-Genie

⭐ 3 · JavaScript · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/TheGhostOfSmittyWerbenjagermanjensen/ComfyUI-Region-Genie) · 个人维护

**给 ComfyUI 用户的区域提示词与区域 LoRA 绘画节点**

ComfyUI 自定义节点：在画布上绘制区域，为每个区域分配独立提示词与 LoRA，通过注意力绑定或模型原生布局格式控制扩散模型的区域生成。支持 MOSS-Image、Ideogram 4、Krea 2、Flux 系列、Anima、SDXL、SD1.5 等模型；提供 SAM 3.1 选物成区、ControlNet 风格引导、火柴人姿势、分块放大、多格式保存及本地 LLM 提示词扩展。通过 ComfyUI Manager、comfy-cli 或手动克隆安装，节点会根据所连模型自动选择区域格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 画布绘制区域，每个区域独立提示词与 LoRA
- 支持 MOSS-Image/Ideogram 4 原生布局格式与 Flux/SDXL 等注意力绑定
- SAM 3.1 从照片选物生成区域，ControlNet 深度/canny/姿势控制
- Mixture of Diffusers 分块放大与 WebP/JPEG/AVIF/PNG 元数据保存

## 适用场景

- 一张图里让不同区域出现不同角色和风格
- 给特定区域单独挂角色或风格 LoRA
- 在照片上圈选物体后局部改图或扩图
- 本地 LLM 辅助扩写区域提示词

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: **Regional prompting and regional LoRAs for ComfyUI.** Draw regions on a canvas, type a prompt for each, and the nod
> L34: |Krea 2, Flux.1, Flux.2 / Klein, Flux 3|By attention: the **Separate** button ties each prompt to its region (it tu

## 星数曲线

```mermaid
xychart-beta
    title "TheGhostOfSmittyWerbenjagermanjensen/ComfyUI-Region-Genie 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `20b19af5ddbe` · [字段定义](../../DATASET.md)*
