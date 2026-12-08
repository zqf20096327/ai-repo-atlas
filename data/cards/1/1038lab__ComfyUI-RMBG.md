# 1038lab/ComfyUI-RMBG

⭐ 2,274 · Python · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/1038lab/ComfyUI-RMBG) · [官网](https://1038lab.github.io/ComfyUI-RMBG/) · 个人维护

**ComfyUI 抠图与分割节点包：去除背景/物体/人脸/服装分割**

一个 ComfyUI 自定义节点集合，利用 RMBG-2.0/3.0、BEN 系列、BiRefNet、SAM/SAM2/SAM3、Florence-2、YOLO、GroundingDINO 等多种模型提供图像背景去除与分割能力，覆盖物体、人脸（19 类面部特征）、服装（18 类）与时尚元素分割，并支持文本提示分割、实时背景替换、透明层提取（AlphaAnything）、视频背景去除（VRMBG）与显存即时卸载。面向使用 ComfyUI 进行图像处理的用户，模型在首次使用时自动下载。50 个节点，UI 提供多语言翻译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集成 20+ 种模型：RMBG、BEN 系列、BiRefNet、SAM/SAM2/SAM3、Florence-2、YOLO 等
- 人脸分割支持 19 类面部特征，服装分割支持 18 类别
- 文本提示分割，支持标签与自然语言两种输入
- 支持 VRAM 即时卸载与 Apple Silicon (MPS) 加速

## 适用场景

- 在 ComfyUI 工作流中批量去除图片背景
- 对人像进行人脸/服装/时尚元素的精细分割
- 通过文本提示分割指定物体并生成遮罩
- 视频逐帧去背景（去闪烁序列抠像）

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: A sophisticated ComfyUI custom node engineered for advanced image background removal and precise segmentation of ob
> L217: - Background Removal (RMBG & RMBG-3.0 Nodes)
> L226:  - All-in-one `AlphaAnything (RMBG)` node supporting 4 adapters: extract fine hairs, glass, smoke, or clean backgr

## 星数曲线

```mermaid
xychart-beta
    title "1038lab/ComfyUI-RMBG 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2221 --> 2273
    line [2225, 2226, 2228, 2230, 2232, 2234, 2235, 2236, 2238, 2240, 2243, 2244, 2251, 2253, 2256, 2258, 2262, 2264, 2265, 2266, 2269, 2269]
```

2026-11-08 2,225 → 2026-12-08 2,269（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `7dd96ee8fa05` · [字段定义](../../DATASET.md)*
