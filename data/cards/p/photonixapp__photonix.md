# photonixapp/photonix

⭐ 1,953 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/photonixapp/photonix) · [官网](https://photonix.org/) · 组织维护

**自托管网络相册服务器：靠图像识别帮你找到照片**

基于 Web 技术的照片管理服务器，部署在家用服务器上后可在任意设备浏览和检索照片库。通过对象识别、人脸识别、位置感知、色彩分析与 CLIP 语义搜索等机器学习模型自动分析照片，实现智能过滤。以 Docker Compose 预构建镜像方式运行，分析负载可拆分到独立的 photonix-ml 容器；提供 LOW_MEMORY、CLASSIFICATION_DISABLED 等环境变量控制分类进程与内存占用，并给出各配置的实测内存数据。项目自述尚未达到 1.0 功能完备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对象识别、人脸识别、位置感知、色彩分析与 CLIP 语义搜索等自动照片分析
- 提供 LOW_MEMORY 单进程分类布局与内存阈值控制（CLASSIFIER_MEMORY_BUFFER_MB 等）
- 分类负载可移至独立 photonix-ml sidecar 容器，与主容器共享 Postgres/Redis/数据卷
- Docker Compose 一键部署，照片放入 data/photos 即被检测导入

## 适用场景

- 在家用服务器上自托管照片库并在多设备访问
- 按拍摄对象、人物、地点、颜色自动过滤查找照片
- 低内存设备上以低内存模式运行照片分析

## 场景标签

`语义搜索` `人脸识别` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L5: This is a photo management application based on web technologies. Run it on your home server and it will let you fin
> L103: By default a single Photonix container runs everything: the web app plus all of
> L104: the AI classifiers (objects, colors, locations, faces, styles, events and CLIP

## 星数曲线

```mermaid
xychart-beta
    title "photonixapp/photonix 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-30", "2027-01-02"]
    y-axis "stars" 1951 --> 1954
    line [1953, 1952, 1953, 1952, 1953, 1953]
```

2026-12-04 1,953 → 2027-01-02 1,953（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b33afb638c09` · [字段定义](../../DATASET.md)*
