# 1038lab/ComfyUI-RMBG

⭐ 2,303 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/1038lab/ComfyUI-RMBG) · [官网](https://1038lab.github.io/ComfyUI-RMBG/) · 组织维护

**ComfyUI 抠图与分割节点包：图像/视频去背景、alpha matting**

面向 ComfyUI 用户的自定义节点集合，聚合 20 余种抠图与分割模型（BiRefNet V2、RMBG-2.0/3.0、BEN 系列、SAM/SAM2/SAM3、Florence-2、YOLO、AlphaAnything、GroundingDINO 等），提供图像/视频背景移除、alpha matting、人脸/服饰/时尚元素分割、文本提示分割与透明层提取，含实时背景替换、VRAM 即时卸载与批量处理。50 个节点支持 7 语言 UI 翻译，模型文件首次使用时自动下载。需作为 ComfyUI 插件运行，依赖 requirements.txt 安装。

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

- 聚合 BiRefNet/RMBG/BEN/SAM/Florence-2/YOLO 等 20 余种模型于 50 个节点
- 图像与视频背景移除（VRMBG）、prompt 引导的 soft alpha matting（MultiMatte）
- 人脸 19 类、服饰 18 类特征的分割节点
- 支持标签式与自然语言两种文本提示分割输入

## 适用场景

- 为生成的图像批量去除背景或替换背景
- 抠取发丝、玻璃、烟雾等半透明前景
- 按文本提示分割画面中的指定物体
- 从视频序列逐帧抠像

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L12: A sophisticated ComfyUI custom node engineered for advanced image background removal and precise segmentation of ob
> L226: - Background Removal (RMBG, BiRefNet V2 & RMBG-3.0 Nodes)
> L232:  - Text-prompted continuous alpha matting built on SAM 3 (`1038lab/MultiMatte`) for hair, glass, and semi-transpar

## 星数曲线

```mermaid
xychart-beta
    title "1038lab/ComfyUI-RMBG 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2239 --> 2308
    line [2244, 2251, 2253, 2256, 2258, 2262, 2264, 2265, 2266, 2269, 2274, 2281, 2284, 2286, 2287, 2288, 2290, 2292, 2293, 2295, 2298, 2299, 2303]
```

2026-11-25 2,244 → 2026-12-24 2,303（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0e0811ab9f99` · [字段定义](../../DATASET.md)*
