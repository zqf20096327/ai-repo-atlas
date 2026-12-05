# LibrePhotos/librephotos

⭐ 8,192 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/LibrePhotos/librephotos) · [官网](https://docs.librephotos.com/) · 组织维护

**自托管照片管理服务：人脸识别与语义搜索整理照片**

自托管的开源照片管理服务，monorepo 包含 Django 6 后端、React 19 前端、Expo 移动端与文档站点。核心功能为时间线浏览、多用户与共享相册、RAW/HEIC 等格式支持；机器学习侧使用 InsightFace 做人脸检测、hdbscan 与多层感知机做人脸聚类、OpenCLIP 与 CLIP 做标注与语义搜索，全部模型经 ONNX Runtime 运行，不依赖 PyTorch。提供 Windows 安装包、Apple silicon 应用、Docker/Compose/Kubernetes 部署，机器学习功能建议 8 GB 以上内存。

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

- 人脸检测与聚类：命名一次后自动建议其余照片
- 基于 CLIP/OpenCLIP 的语义搜索（如"dog on a beach"）与相似照片检索
- 支持 RAW、HEIC、JPEG XL 及视频、live photos
- 单一镜像、Docker Compose（可选 NVIDIA GPU）、Kubernetes 等多种部署方式

## 适用场景

- 自托管个人照片库并自动完成人脸归类
- 用自然语言语义搜索检索照片内容
- 家庭/团队多用户共享相册与公开链接

## 场景标签

`人脸识别` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L10: A self-hosted, open-source photo management service with automatic face recognition, object detection, and semantic
> L55:  - Scans your existing folders and accepts uploads from the web and mobile apps

## 星数曲线

```mermaid
xychart-beta
    title "LibrePhotos/librephotos 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 8104 --> 8200
    line [8123, 8112, 8138, 8147, 8153, 8155, 8159, 8164, 8167, 8174, 8178, 8179, 8182, 8183, 8186, 8188, 8187, 8188, 8190, 8191, 8192]
```

2026-11-02 8,123 → 2026-12-05 8,192（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f3f278a8d642` · [字段定义](../../DATASET.md)*
