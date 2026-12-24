# yakhyo/uniface

⭐ 2,422 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yakhyo/uniface) · [官网](https://yakhyo.github.io/uniface/) · 个人维护 · 中文 README

**Python 人脸分析统一库：检测/识别/属性/防伪等**

UniFace 是一个 Python 人脸分析库，将人脸检测、识别、跟踪、关键点、网格、解析、视线、属性、活体防伪、匿名化等任务封装到统一 API（如 FaceAnalyzer）中。各任务在 Model Zoo 中列出对应模型（检测用 RetinaFace/SCRFD 等，识别用 AdaFace/EdgeFace 等），默认用 RetinaFace 检测、EdgeFace 提取 512 维嵌入，权重首次使用时下载。安装时通过 pip extras 选择 CPU 或 GPU 运行时。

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

- 覆盖 14 类人脸分析任务，每类任务提供多个可选模型
- FaceAnalyzer 统一入口：检测输出 bbox、置信度与关键点，默认 EdgeFace 提取 512 维嵌入
- FAISS 向量库支持的嵌入检索，视频跟踪提供持久 ID
- 支持 CPU、Apple Silicon 与 CUDA 三种运行环境

## 适用场景

- 从照片或视频中检测、识别并跟踪人脸
- 估计年龄性别、情绪、视线与头部姿态等人脸属性
- 做人脸质量评估与活体防伪检测
- 对人脸图像做匿名化或抠像处理

## 场景标签

`人脸识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L15:  UniFace is a Python library for face detection, recognition,
> L58: |Task|Models|
> L76: Runs on CPU, Apple Silicon and CUDA. Weights download on first use.

## 星数曲线

```mermaid
xychart-beta
    title "yakhyo/uniface 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2281 --> 2434
    line [2293, 2301, 2302, 2306, 2308, 2319, 2350, 2354, 2362, 2364, 2372, 2374, 2377, 2383, 2386, 2389, 2390, 2397, 2400, 2407, 2412, 2414, 2417, 2419, 2422]
```

2026-11-25 2,293 → 2026-12-24 2,422（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d5a041022019` · [字段定义](../../DATASET.md)*
