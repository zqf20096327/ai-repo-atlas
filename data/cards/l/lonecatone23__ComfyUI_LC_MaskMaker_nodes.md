# lonecatone23/ComfyUI_LC_MaskMaker_nodes

⭐ 32 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/lonecatone23/ComfyUI_LC_MaskMaker_nodes) · 个人维护

**为 ComfyUI 提供遮罩、抠像与细化处理的 34 个自定义节点**

lonecatone23 发布的 ComfyUI 自定义节点包（v0.30.5，34 个 Python 节点），覆盖遮罩绘制与精修、抠像（BiRefNet 背景移除、SAM 3 面部/手部细节器）、扩图画布操作、360 全景视图、表情编辑、人像裁剪、旧照片损伤检测以及图像图层混合。模型按需加载，与作者的 LC123 节点包配套使用但保持独立可导入。README 以节点功能表形式逐一说明各节点参数与输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 个 Python 节点，覆盖遮罩、分割、抠像、扩图、升频等环节
- 基于 SAM 3 的面部/手部 Smart Detailer 与交互式遮罩绘制
- BiRefNet 背景移除节点复用 ComfyUI 内置加载器，无额外依赖
- trimap 精修支持 vitmatte 与 guided_filter 两种边缘细化方法

## 适用场景

- 在 ComfyUI 工作流中生成人物/物体遮罩用于局部重绘
- 批量抠像并把主体放到纯色背景上
- 修复老照片扫描件上的划痕与污点检测
- 从单张 360 全景图生成同一房间的多个相机视角

## 场景标签

`图像生成` `目标检测` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: Mask, matting, segmentation and image-adjustment nodes for ComfyUI by lonecatone23.
> L8: - **Version:** 0.30.5 · **34 Python nodes**
> L27: |**LC Remove Background ✂️**|Cut the subject out with a BiRefNet model. Outputs **cutout** (RGBA), **mask**, and **

## 星数曲线

```mermaid
xychart-beta
    title "lonecatone23/ComfyUI_LC_MaskMaker_nodes 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-26 32 → 2027-01-01 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ae59684333ff` · [字段定义](../../DATASET.md)*
