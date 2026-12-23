# yakhyo/uniface

⭐ 2,419 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yakhyo/uniface) · [官网](https://yakhyo.github.io/uniface/) · 个人维护

**Python 人脸分析库：检测/识别/属性等一体化推理**

UniFace 是统一的人脸分析 Python 库，通过 FaceAnalyzer 组合多个预训练模型，覆盖人脸检测、识别、跟踪、关键点、网格、解析、抠图、视线、头姿、年龄性别、情绪、质量、活体与匿名化等任务，并内置 FAISS 向量检索。按 CPU 与 CUDA 提供两种 pip 安装变体，权重首次使用时下载。部分预训练权重许可证非 MIT，商用前需自行核查；与 Rocket Software 的 Uniface 产品无关联。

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

- FaceAnalyzer 默认用 RetinaFace 检测 + EdgeFace 提取 512 维嵌入
- 任务表覆盖检测/识别/跟踪/解析/抠图/视线/头姿/属性/情绪/活体等
- 内置 FAISS 向量库做嵌入搜索
- 提供 CPU/CUDA 两种 pip 安装变体

## 适用场景

- 从图片或视频中检测人脸并提取识别嵌入
- 估计年龄、性别、情绪、视线与头姿
- 做人脸活体检测与匿名化打码

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L15:  UniFace is a Python library for face detection, recognition,
> L16:  tracking, landmarks, face mesh, parsing, gaze, attributes, anti-spoofing and more.
> L42: Save a photo as `photo.jpg` in your working directory. `FaceAnalyzer` uses RetinaFace to detect faces

## 星数曲线

```mermaid
xychart-beta
    title "yakhyo/uniface 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2273 --> 2432
    line [2286, 2293, 2301, 2302, 2306, 2308, 2319, 2350, 2354, 2362, 2364, 2372, 2374, 2377, 2383, 2386, 2389, 2390, 2397, 2400, 2407, 2412, 2414, 2417, 2419]
```

2026-11-24 2,286 → 2026-12-23 2,419（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0b7b0ebc062b` · [字段定义](../../DATASET.md)*
