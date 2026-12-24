# LibrePhotos/librephotos

⭐ 8,251 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/LibrePhotos/librephotos) · [官网](https://docs.librephotos.com/) · 组织维护

**自托管照片管理服务：人脸识别、物体检测与语义搜索**

面向自托管用户的开源照片管理服务，核心机制是本地机器学习流水线：InsightFace 人脸检测与聚类、OpenCLIP 打标/语义搜索/相似照片检索、PP-OCRv6 文字识别、LFM2.5-VL 图像描述，全部经 ONNX Runtime 运行且不依赖 PyTorch。功能覆盖时间线、地图、多用户共享相册、RAW/HEIC/JPEG XL 支持、OIDC 单点登录。提供 Windows 安装包、Mac 应用、单容器、Docker Compose、Kubernetes、Unraid 等多种部署方式，另有 Expo 移动端与 Tauri 桌面查看器。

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

- 人脸检测与聚类：命名一次即自动建议其余照片
- OpenCLIP 语义搜索（如“海滩上的狗”）与相似照片检索
- 全部模型经 ONNX Runtime 运行，Docker 中可通过 WebGPU 插件用 Intel/AMD/NVIDIA GPU
- 支持 RAW、HEIC、JPEG XL、视频与实况照片

## 适用场景

- 在自家服务器上集中管理照片库并支持网页/移动端上传
- 按人脸自动整理并标记家庭成员照片
- 用自然语言语义搜索照片内容
- 多用户共享相册与公共链接分享

## 场景标签

`语义搜索` `人脸识别` `OCR` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L10: A self-hosted, open-source photo management service with automatic face recognition, object detection, and semantic
> L60:  - Face detection and clustering: name a person once and the rest is suggested
> L63:  - Semantic search ("dog on a beach") and search by metadata

## 星数曲线

```mermaid
xychart-beta
    title "LibrePhotos/librephotos 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 8177 --> 8257
    line [8183, 8186, 8188, 8187, 8188, 8190, 8191, 8192, 8193, 8194, 8196, 8201, 8204, 8206, 8207, 8214, 8215, 8220, 8226, 8233, 8240, 8246, 8247, 8251]
```

2026-11-25 8,183 → 2026-12-24 8,251（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5f12921749a3` · [字段定义](../../DATASET.md)*
