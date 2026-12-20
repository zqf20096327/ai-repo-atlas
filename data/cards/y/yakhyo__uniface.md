# yakhyo/uniface

⭐ 2,412 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/yakhyo/uniface) · [官网](https://yakhyo.github.io/uniface/) · 个人维护 · 中文 README

**面向开发者的 Python 人脸分析库，覆盖 15 类任务**

UniFace 是一个 Python 人脸分析库，整合多种开源模型提供 15 类能力：检测（RetinaFace/SCRFD 等 6 种）、识别（AdaFace/ArcFace 等 7 种）、跟踪、关键点与人脸网格、解析与人像抠图、视线与头部姿态估计、年龄性别等属性、情绪、质量评估、活体反欺诈及 5 种模糊匿名化。FaceAnalyzer 一次调用完成检测、对齐与识别；属性模型需显式启用。权重首次使用时下载，MIT 许可但部分预训练权重需另行核查商用条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 类人脸任务统一 API，FaceAnalyzer 一次调用完成检测/对齐/识别
- 支持 CPU、Apple Silicon 与 CUDA 运行
- 内置 FAISS 向量库的人脸嵌入检索
- 属性（年龄/性别/情绪/状态）为 opt-in 可选模型

## 适用场景

- 人脸识别与活体检测系统的原型与部署
- 视频人脸跟踪与关键点/网格分析
- 人脸图像匿名化处理
- 人脸质量评估与属性分析

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L15:  UniFace is a lightweight, production-ready Python library for face detection, recognition,
> L16:  tracking, landmarks, face mesh, parsing, gaze, attributes, anti-spoofing and more.
> L71: Runs on CPU, Apple Silicon and CUDA. Weights download on first use.

## 星数曲线

```mermaid
xychart-beta
    title "yakhyo/uniface 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2264 --> 2425
    line [2277, 2281, 2286, 2293, 2301, 2302, 2306, 2308, 2319, 2350, 2354, 2362, 2364, 2372, 2374, 2377, 2383, 2386, 2389, 2390, 2397, 2400, 2407, 2412, 2412]
```

2026-11-21 2,277 → 2026-12-20 2,412（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `dce1ee74c695` · [字段定义](../../DATASET.md)*
