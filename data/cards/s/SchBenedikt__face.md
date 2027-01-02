# SchBenedikt/face

⭐ 36 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/SchBenedikt/face) · [官网](https://dev.to/techtech/face-recognition-system-that-actually-works-453e) · 个人维护

**自托管本地人脸识别与照片搜索工具，私有检索照片中的人物**

本地运行的人脸索引与搜索系统：导入照片后用 Buffalo_L 嵌入（SCRFD/RetinaFace 检测）做人脸向量化，通过 ChromaDB 相似度检索与 SQLite 元数据索引，回答某张人脸出现在哪些照片中。提供 Streamlit UI、Python 库 face_service、HTTP REST 服务与 Python SDK，并兼容 Immich ML 端点与 Nextcloud 客户端。默认绑定 127.0.0.1、无云账户，人脸嵌入保留在本地；仅处理获得授权的图片，不做公共网络搜索。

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

- Buffalo_L 嵌入 + SCRFD 检测（RetinaFace 回退）与余弦排序
- ChromaDB 向量检索 + SQLite 元数据索引两级存储
- 版本化 REST API 1.4.0、OpenAPI 文档与 Python SDK
- Immich 兼容 /predict ML 端点与 Nextcloud PHP 客户端示例

## 适用场景

- 在自己的照片库中搜索某个人物出现的照片
- 通过 Immich 或 Nextcloud 接入人脸识别能力
- 对本地照片做分组整理并人工确认命名

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L10: **Private face search for your own photo collection.**
> L19: Face Search indexes faces from photos you are allowed to process and answers one
> L148: - **Face search:** Buffalo_L embeddings, SCRFD when available (RetinaFace
> L163: - **Integration ready:** versioned HTTP API `1.4.0` (`/v1`), OpenAPI docs at

## 星数曲线

```mermaid
xychart-beta
    title "SchBenedikt/face 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 29 --> 37
    line [30, 31, 32, 33, 35, 36, 36]
```

2026-12-04 30 → 2027-01-02 36（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8e73447d27a1` · [字段定义](../../DATASET.md)*
