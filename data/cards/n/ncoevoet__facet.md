# ncoevoet/facet

⭐ 468 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ncoevoet/facet) · [官网](https://ncoevoet.github.io/facet/) · 个人维护

**本地照片评分与选片工具：打分、整理并以人脸/语义搜索浏览图库**

Facet 是运行在本机的照片分析与选片引擎：对每张照片按美学质量、构图、人脸清晰度等 9 个维度打分，自动识别连拍、闭眼、重复与相似组，并以 Web 图库提供筛选、语义搜索、时间线、地图、人物聚类与相册整理。支持 JPEG、HEIF/HEIC、10 种 RAW、JPEG XL 等格式。全部在本地运行，无云端、账号或 API key；需注意 README 声明其会下载模型并保留 ONNX Runtime 在 Windows 上的部分启动事件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 维度照片评分与 30+ 内容类别的分类加权打分
- 连拍检测、闭眼检测、相似分组与一键 Auto-cull（含干跑预览）
- 人脸识别聚类与自然语言语义搜索（基于嵌入）
- MCP 端点允许助手以可撤销令牌搜索/整理图库

## 适用场景

- 拍摄后批量选片，自动剔除闭眼、模糊与重复照片
- 本地整理大容量照片库并按人物、场景、地点检索
- 无需云服务地为客户生成选片校样链接
- 通过 MCP 让 AI 助手代为搜索和整理照片库

## 场景标签

`语义搜索` `人脸识别` `图像视频处理` · 领域:知识与检索

## 证据(README 行号)

> L5: Facet is a local photo-analysis and culling engine. It scores each image across 9 dimensions — from aesthetic qualit
> L29: Each photo is scored across 9 dimensions: aesthetic quality, composition, face quality, eye sharpness, technical sh
> L148: - **An NVIDIA GPU** on the `12gb`/`16gb`/`24gb` profiles unlocks the strongest models: TOPIQ, SigLIP 2, VLM taggin

## 星数曲线

```mermaid
xychart-beta
    title "ncoevoet/facet 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 398 --> 471
    line [404, 407, 408, 410, 413, 414, 416, 417, 421, 425, 429, 432, 434, 436, 440, 443, 445, 447, 449, 453, 457, 458, 460, 461, 463, 465]
```

2026-11-25 404 → 2026-12-24 465（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `71cc3353ce8e` · [字段定义](../../DATASET.md)*
