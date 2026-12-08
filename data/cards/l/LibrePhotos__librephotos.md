# LibrePhotos/librephotos

⭐ 8,196 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/LibrePhotos/librephotos) · [官网](https://docs.librephotos.com/) · 组织维护

**自托管照片管理服务，提供人脸识别与语义搜索**

自托管的开源照片管理服务：支持 RAW/HEIC/JPEG XL 等格式、视频与实况照片、时间线与地图、多用户与共享相册、OpenID Connect 单点登录。机器学习部分使用 ONNX Runtime 运行全部模型：InsightFace 人脸检测、hdbscan 聚类、OpenCLIP ViT-B/32 支持标注/语义搜索/相似照片、PP-OCR 文字识别、LFM2.5-VL 图片描述。提供 Windows 安装包、Mac Apple Silicon 应用、Docker 单容器/Compose、Kubernetes 等多种部署方式，最低 4 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- InsightFace 人脸检测与 hdbscan/scikit-learn 聚类
- OpenCLIP ViT-B/32 一个模型支撑标注、语义搜索与相似照片
- 全部模型经 ONNX Runtime 运行，不依赖 PyTorch，Docker 中可经 WebGPU 插件用 GPU
- monorepo 含后端、React 前端、Expo 移动端、Tauri 桌面查看器

## 适用场景

- 在家用服务器或 NAS 上自托管个人照片库
- 按人脸自动整理并命名家庭照片
- 用自然语言在照片库中做语义搜索（如“dog on a beach”）
- 多用户共享相册并通过公开链接分享

## 场景标签

`语义搜索` `人脸识别` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L10: A self-hosted, open-source photo management service with automatic face recognition, object detection, and semantic
> L92: - **Face detection:** InsightFace
> L98: - **ML runtime:** ONNX Runtime for every model, no PyTorch; in Docker also on an Intel, AMD or NVIDIA GPU through i

## 星数曲线

```mermaid
xychart-beta
    title "LibrePhotos/librephotos 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 8133 --> 8199
    line [8138, 8147, 8153, 8155, 8159, 8164, 8167, 8174, 8178, 8179, 8182, 8183, 8186, 8188, 8187, 8188, 8190, 8191, 8192, 8193, 8194, 8194]
```

2026-11-08 8,138 → 2026-12-08 8,194（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9f34b149aa08` · [字段定义](../../DATASET.md)*
