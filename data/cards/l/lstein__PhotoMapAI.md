# lstein/PhotoMapAI

⭐ 93 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/lstein/PhotoMapAI) · [官网](https://lstein.github.io/PhotoMapAI/) · 个人维护 · 中文 README

**本地照片收藏的 AI 语义地图浏览器与相似度搜索工具**

面向大型本地照片收藏的图像浏览与搜索工具，基于 CLIP 模型实现文本与图像相似度搜索、主题聚类与交互式幻灯片，核心是按内容聚合并可视化图像的"语义地图"。支持多相册管理、书签、HEIC 等多种格式、视频按抽帧索引，并提供策展模式用于挑选 LoRA 训练集；可读取 InvokeAI 生成图的完整参数。所有图像保留在本地。提供 macOS/Windows/Linux 原生安装包及 PyPI、Docker、源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 CLIP 的文本与图像相似度搜索，可组合并设置排除词
- 按内容自动聚类的交互式语义地图可视化
- 策展模式辅助挑选适合 LoRA/分类器训练的图像子集
- InvokeAI 集成：读取并复制完整生成图参数 JSON

## 适用场景

- 浏览和管理多相册照片库
- 查看照片 GPS 与拍摄参数元数据

## 场景标签

`图像视频处理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: PhotoMapAI is a fast, modern image browser and search tool for large photo collections. It uses the CLIP computer vi
> L13: - AI-based text and image similarity search
> L14: - Thematic image clustering and visualization

## 星数曲线

```mermaid
xychart-beta
    title "lstein/PhotoMapAI 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-11", "2026-11-13", "2026-12-04", "2026-12-05"]
    y-axis "stars" 88 --> 94
    line [89, 90, 91, 92, 93, 93]
```

2026-11-02 89 → 2026-12-05 93（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3db2ecf475f4` · [字段定义](../../DATASET.md)*
