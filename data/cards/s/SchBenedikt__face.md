# SchBenedikt/face

⭐ 35 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/SchBenedikt/face) · [官网](https://dev.to/techtech/face-recognition-system-that-actually-works-453e) · 个人维护

**本地照片人脸检索应用：在自己相册中查找某人出现的照片**

基于 Python 与 Streamlit 的本地人脸索引与检索应用：导入有权处理的图片后，用 Buffalo_L 嵌入（RetinaFace 检测、余弦排序、可调阈值）建立本地索引，回答"这个人出现在我哪些照片里"，结果由用户人工复核，不做公开网络搜索。支持人物命名、分组复核、备份迁移与隐私删除；提供 Docker 镜像、安装脚本和 PyPI 包，后者可作为 HTTP REST 服务嵌入 Immich 或 Nextcloud。默认仅绑定 127.0.0.1，README 提示人脸嵌入属生物特征数据需妥善保护。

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

- Buffalo_L 嵌入 + 余弦排序的本地人脸检索，阈值可调（Balanced/High Precision/High Recall 预设）
- 密度感知混合分组算法产出待复核人脸分组，默认不自动指派
- PyPI 包提供 Python 库、REST 服务及 Immich 兼容 ML 端点（/predict）
- 默认仅绑定 127.0.0.1，支持 OIDC 登录、token 鉴权与本地数据永久删除

## 适用场景

- 在个人照片库中查找某个人物出现的所有照片
- 给本地相册中未命名的人脸分组并命名管理
- 为 Immich 或 Nextcloud 提供自托管的人脸识别后端

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L20: > **What is this?** You import photos you are authorized to process. The app
> L93: - **Face search** with Buffalo_L embeddings (RetinaFace-first, aligned
> L148: - **Immich-compatible ML endpoints** – `GET /ping`, `GET /`, and `POST /predict`

## 星数曲线

```mermaid
xychart-beta
    title "SchBenedikt/face 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 27 --> 36
    line [28, 29, 30, 31, 32, 33, 35]
```

2026-11-23 28 → 2026-12-22 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d12cf9962484` · [字段定义](../../DATASET.md)*
