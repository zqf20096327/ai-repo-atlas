# SchBenedikt/face

⭐ 35 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/SchBenedikt/face) · [官网](https://dev.to/techtech/face-recognition-system-that-actually-works-453e) · 个人维护

**本地人脸检测与识别应用：在自己照片集中查找特定人物**

基于 Python/Streamlit 的本地照片人脸索引与搜索工具：导入照片后用 Buffalo_L 嵌入（SCRFD/RetinaFace 检测）建立本地索引，以余弦相似度排名回答"这个人出现在哪些照片"；含双人互 kNN 分组、人工审核命名、备份迁移与隐私删除控制。提供 Docker 镜像、setup 脚本与 PyPI 包（smart-face-recognition）三种安装途径，PyPI 包可作 Python 库、HTTP 服务或 Immich ML 后端嵌入。首启需联网下载模型权重，之后全程本地运行。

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

- Buffalo_L 嵌入 + 余弦排名的本地人脸搜索，阈值可调（默认 0.40）
- 互 kNN 两级分组算法生成待审核人脸组，不自动赋名
- PyPI 包提供 Python 库、HTTP REST 服务与 Immich 兼容 ML 端点
- 默认仅绑定 127.0.0.1，支持令牌鉴权与本地数据永久删除

## 适用场景

- 在个人照片库中查找某个人物出现的照片
- 为 Immich 相册提供本地人脸识别 ML 后端
- 通过 REST 服务为 Nextcloud 应用接入人脸搜索
- 对自己有权处理的照片做人脸聚类并人工命名归档

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L20: > **What is this?** You import photos you are authorized to process. The app
> L96: - **Face search** with Buffalo_L embeddings (SCRFD when its local ONNX
> L152: - **Immich-compatible ML endpoints** – `GET /ping`, `GET /`, and `POST /predict`

## 星数曲线

```mermaid
xychart-beta
    title "SchBenedikt/face 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 27 --> 36
    line [28, 29, 30, 31, 32, 33, 35, 35]
```

2026-11-24 28 → 2026-12-23 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0171d4257532` · [字段定义](../../DATASET.md)*
