# LibrePhotos/librephotos

⭐ 8,214 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/LibrePhotos/librephotos) · [官网](https://docs.librephotos.com/) · 组织维护

**自托管照片管理服务：人脸识别、物体检测与语义搜索**

自托管的开源照片管理服务，使用机器学习提供人脸检测聚类、图像描述生成、标签与语义搜索。支持 RAW/HEIC/JPEG XL 等格式、视频、多用户共享相册、地图与反向地理编码、OpenID Connect 单点登录。采用 monorepo 结构：Django 后端、React 前端、Expo 移动端、Tauri 桌面查看器；所有模型经 ONNX Runtime 运行，不依赖 PyTorch，Docker 环境下可通过 WebGPU 插件使用 Intel/AMD/NVIDIA GPU。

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

- 人脸检测聚类与命名建议（InsightFace + hdbscan）
- OpenCLIP ViT-B/32 驱动标签、语义搜索与相似照片
- 全部模型经 ONNX Runtime 运行，Docker 中支持 Intel/AMD/NVIDIA GPU
- Windows 安装包与 Mac Apple silicon 版本无需 Docker 或 Python

## 适用场景

- 自建相册服务，替代托管在云端的照片库
- 用语义搜索按内容查找照片（如"dog on a beach"）
- 多用户共享照片与相册、生成公开链接
- 扫描本地已有文件夹并自动整理时间线与事件相册

## 场景标签

`语义搜索` `人脸识别` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L10: A self-hosted, open-source photo management service with automatic face recognition, object detection, and semantic
> L98: - **ML runtime:** ONNX Runtime for every model, no PyTorch; in Docker also on an Intel, AMD or NVIDIA GPU through i

## 星数曲线

```mermaid
xychart-beta
    title "LibrePhotos/librephotos 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 8170 --> 8218
    line [8174, 8178, 8179, 8182, 8183, 8186, 8188, 8187, 8188, 8190, 8191, 8192, 8193, 8194, 8196, 8201, 8204, 8206, 8207, 8214, 8214]
```

2026-11-17 8,174 → 2026-12-16 8,214（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `59a0b0be6f0b` · [字段定义](../../DATASET.md)*
