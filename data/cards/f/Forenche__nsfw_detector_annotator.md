# Forenche/nsfw_detector_annotator

⭐ 19 · Python · MIT · 推送 2026-10-02 · [GitHub](https://github.com/Forenche/nsfw_detector_annotator) · [官网](https://nsfw-detector-annotator.streamlit.app/) · 个人维护

**基于 YOLO 的 NSFW 图片检测与标注 Web 应用**

基于 Streamlit 的 Web 应用，使用两个 YOLO 模型：分类模型将图像分为 drawing、hentai、normal、porn、sexy 五类；分割模型检测并标注显式区域（如 breast、female_genital 等），支持按可调强度模糊处理。支持上传批量图像或视频，对视频逐帧检测并模糊后返回标注结果。通过 git clone 克隆仓库、pip 安装依赖、streamlit run 启动运行，采用 MIT 许可。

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

- YOLO 分类模型将图像分为 5 类
- YOLO 分割模型检测显式区域并支持可调强度模糊
- 支持视频逐帧检测与模糊
- Streamlit 交互式界面

## 适用场景

- 上传图片批量检测并模糊显式内容
- 上传视频做逐帧内容审核
- 查看模型的混淆矩阵结果

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L8: A Streamlit-based web application for detecting, classifying, and blurring explicit content in images using YOLO mod
> L14: The **NSFW Detector & Annotator** is a tool designed to classify images into categories such as `drawing`, `hentai`

## 星数曲线

```mermaid
xychart-beta
    title "Forenche/nsfw_detector_annotator 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8d63328bf0d4` · [字段定义](../../DATASET.md)*
