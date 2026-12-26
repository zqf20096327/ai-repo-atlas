# Acly/comfyui-inpaint-nodes

⭐ 1,264 · Python · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/Acly/comfyui-inpaint-nodes) · 个人维护

**ComfyUI 图像修补节点集：Fooocus/LaMa/MAT 修补与外扩**

为 ComfyUI 提供图像修补（inpaint）与外扩（outpaint）功能的自定义节点集合：包含将 SDXL checkpoint 转换为修补模型的 Fooocus 节点、Krea 2 AnyPaint LoRA 节点、LaMa/MAT 修补模型加载与推理节点，以及掩码扩展/收缩/填充/模糊等预处理节点和颜色匹配、去噪合成掩码后处理节点。安装方式为 ComfyUI Manager 搜索、放入 custom_nodes 目录或 git clone；telea/navier-stokes 填充模式需额外安装 OpenCV。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fooocus 修补模型可将 SDXL checkpoint 转为修补模型
- 支持 LaMa 与 MAT 修补模型用于外扩与物体移除
- 提供 Expand/Shrink/Stabilize 掩码与三种填充模式的预处理节点
- 颜色匹配与去噪合成掩码等后处理节点

## 适用场景

- 在 ComfyUI 中对图像指定区域进行修补或内容替换
- 图像外扩（outpainting）前做掩码预处理
- 移除图像中的物体并平滑填补背景
- 修补结果出现整体色偏时做掩码颜色校正

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # ComfyUI Inpaint Nodes
> L3: Nodes for better inpainting with ComfyUI: Fooocus inpaint model for SDXL, LaMa, MAT,
> L8: Adds two nodes which allow using Fooocus inpaint model.

## 星数曲线

```mermaid
xychart-beta
    title "Acly/comfyui-inpaint-nodes 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 1252 --> 1265
    line [1253, 1254, 1255, 1256, 1255, 1256, 1257, 1258, 1259, 1258, 1260, 1261, 1260, 1261, 1262, 1264, 1264]
```

2026-11-27 1,253 → 2026-12-26 1,264（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `53c9307ac13e` · [字段定义](../../DATASET.md)*
