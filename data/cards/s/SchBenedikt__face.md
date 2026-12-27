# SchBenedikt/face

⭐ 35 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/SchBenedikt/face) · [官网](https://dev.to/techtech/face-recognition-system-that-actually-works-453e) · 个人维护

**本地人脸检测与识别工具：在自有照片集中搜索人物**

以 Streamlit 运行的本地人脸检索应用：导入照片后检测人脸、本地索引嵌入向量，回答"某个人出现在我哪些照片里"，输出可人工复核的排序结果，不搜索公共网络。提供 Buffalo_L 嵌入管线（SCRFD/RetinaFace 检测）、余弦排序、可调阈值、mutual-kNN 人脸分组、实时摄像头检测，以及可选的年龄/性别/表情估计。另以 PyPI 包形式提供可复用的 Python 库、HTTP REST 服务和 Immich 兼容端点。默认仅绑定 127.0.0.1，输出为排序信号而非身份证明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地索引与检索，默认仅绑定 127.0.0.1，无需云服务与账号
- Buffalo_L 嵌入 + SCRFD/RetinaFace 检测，余弦排序与可调阈值预设
- 互-kNN 两级分组算法，5 万张以上切换 IVF-Flat 索引
- PyPI 包提供 Python 库、HTTP 服务与 Immich 兼容 /predict 端点

## 适用场景

- 在自己的照片集中检索某个人出现的照片
- 将人脸识别管线嵌入 Immich 或 Nextcloud 应用作为 ML 后端
- 通过本地摄像头实时识别已命名的人脸
- 整理照片库并对未命名人脸分组后人工命名

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L20: > **What is this?** You import photos you are authorized to process. The app
> L103: - **Face search** with Buffalo_L embeddings (SCRFD when its local ONNX
> L158: ## 📦 PyPI package `smart-face-recognition`

## 星数曲线

```mermaid
xychart-beta
    title "SchBenedikt/face 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-27"]
    y-axis "stars" 28 --> 36
    line [29, 30, 31, 32, 33, 35, 35]
```

2026-11-28 29 → 2026-12-27 35（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fb3170573c18` · [字段定义](../../DATASET.md)*
