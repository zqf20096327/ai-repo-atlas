# SchBenedikt/face

⭐ 35 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/SchBenedikt/face) · [官网](https://dev.to/techtech/face-recognition-system-that-actually-works-453e) · 个人维护

**本地照片库中按人脸检索人物的应用：全离线索引与搜索**

面向个人照片收藏的本地人脸检索应用：导入有授权的照片后，用 Buffalo_L 嵌入（SCRFD/RetinaFace 检测）建本地索引，回答"这个人出现在我的哪些照片里"，输出带阈值可调的排序结果供人工复核；不做公网搜索，相似人脸可能误报。可通过 Docker 镜像或 setup 脚本运行，绑定 127.0.0.1，默认需联网下载模型权重后全本地运行。PyPI 包提供 face_service 库、HTTP REST 服务及 Immich 兼容的 /predict 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Buffalo_L 嵌入 + 余弦排序 + 阈值预设（Balanced/High Precision/High Recall）
- 两层 mutual-kNN 分组算法，5 万脸起切换 IVF-Flat 索引支持 10 万级扩展
- PyPI 包含 Python 库、HTTP 服务（含 OpenAPI 文档）与 Immich 兼容 ML 端点
- 隐私控制：默认仅绑定 127.0.0.1，可删除本地索引与派生数据

## 适用场景

- 在个人照片库里查找某人出现在哪些照片
- 给检测出的人脸分组并命名管理人物
- 作为 Immich 或 Nextcloud 应用的本地人脸识别后端

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L21: > detects faces, indexes them locally, and answers: *“On which of my photos
> L103: - **Face search** with Buffalo_L embeddings (SCRFD when its local ONNX

## 星数曲线

```mermaid
xychart-beta
    title "SchBenedikt/face 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 28 --> 36
    line [29, 30, 31, 32, 33, 35, 35]
```

2026-11-25 29 → 2026-12-24 35（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `85662c03a58a` · [字段定义](../../DATASET.md)*
