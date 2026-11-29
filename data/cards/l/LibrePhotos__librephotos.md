# LibrePhotos/librephotos

⭐ 8,187 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/LibrePhotos/librephotos) · [官网](https://docs.librephotos.com/) · 组织维护

**自托管照片管理服务，带人脸识别与语义搜索**

基于 Django 6 与 React 的单仓库自托管照片管理服务，采用 Docker 部署。机器学习功能内置在服务中：InsightFace 人脸检测、hdbscan 人脸聚类、LFM2.5-VL 图像描述、OpenCLIP 语义搜索与相似照片，全部模型经 ONNX Runtime 运行，不依赖 PyTorch。支持 RAW/HEIC/JPEG XL 格式、视频、多用户共享相册、OpenID Connect 单点登录，提供 Web 客户端与 Expo 移动端。最低内存 4 GB，机器学习功能建议 8 GB+。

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

- 人脸检测与聚类：标注一次后自动建议其余照片
- 语义搜索（如"dog on a beach"）基于 CLIP/OpenCLIP
- 所有模型经 ONNX Runtime 运行，无 PyTorch
- 单容器/Compose/Kubernetes/Unraid/Windows 独立文件多种部署方式

## 适用场景

- 在自己的服务器上搭建私人照片库并自动整理
- 按人物、地点、事件浏览和检索家庭照片
- 扫描现有文件夹并从网页或手机上传照片

## 场景标签

`语义搜索` `人脸识别` · 领域:知识与检索

## 证据(README 行号)

> L10: A self-hosted, open-source photo management service with automatic face recognition, object detection, and semantic
> L93: - **ML runtime:** ONNX Runtime for every model, no PyTorch

## 星数曲线

```mermaid
xychart-beta
    title "LibrePhotos/librephotos 星数(近 21 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 8105 --> 8195
    line [8116, 8117, 8118, 8121, 8123, 8112, 8138, 8147, 8153, 8155, 8159, 8164, 8167, 8174, 8178, 8179, 8182, 8183, 8186, 8188, 8187]
```

2026-10-27 8,116 → 2026-11-29 8,187（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `103ff55bf8fb` · [字段定义](../../DATASET.md)*
