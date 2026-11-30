# LibrePhotos/librephotos

⭐ 8,188 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/LibrePhotos/librephotos) · [官网](https://docs.librephotos.com/) · 组织维护

**自托管照片管理服务：人脸识别、物体检测与语义搜索**

自托管的开源照片管理服务，基于 Django 后端与 React 前端，支持 RAW/HEIC/JPEG XL 等格式、时间线浏览、多用户、共享相册与移动端应用。机器学习部分提供人脸检测与聚类、基于 LFM2.5-VL 的图像描述生成、基于 OpenCLIP/CLIP 的语义搜索与相似照片查找，全部模型经 ONNX Runtime 运行。部署方式包括单容器、Docker Compose（可选 NVIDIA GPU 加速）、Kubernetes 与 Windows 独立可执行文件；最低要求 4 GB 内存，ML 功能建议 8 GB 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人脸检测与聚类：命名一人后自动建议其余照片
- 语义搜索（如 "dog on a beach"）与按元数据搜索
- 支持 RAW、HEIC、JPEG XL 格式及 RAW+JPEG 成对展示
- 所有模型经 ONNX Runtime 运行，不依赖 PyTorch

## 适用场景

- 在自有服务器上集中管理和浏览家庭照片库
- 自动按人物整理照片并生成相册
- 用自然语言语义搜索大量照片

## 场景标签

`语义搜索` `人脸识别` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L10: A self-hosted, open-source photo management service with automatic face recognition, object detection, and semantic
> L62:  - Single sign-on through OpenID Connect

## 星数曲线

```mermaid
xychart-beta
    title "LibrePhotos/librephotos 星数(近 21 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 8105 --> 8195
    line [8117, 8118, 8121, 8123, 8112, 8138, 8147, 8153, 8155, 8159, 8164, 8167, 8174, 8178, 8179, 8182, 8183, 8186, 8188, 8187, 8188]
```

2026-10-28 8,117 → 2026-11-30 8,188（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `1c583f57b108` · [字段定义](../../DATASET.md)*
