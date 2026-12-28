# ncoevoet/facet

⭐ 472 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ncoevoet/facet) · [官网](https://ncoevoet.github.io/facet/) · 个人维护 · 中文 README

**本地照片评分筛选与画廊应用：人脸识别与语义检索，无云端**

Facet 是本地运行的照片分析与筛选引擎：对每张照片按美学质量、构图、人脸清晰度等 9 个维度评分，并通过 Web 画廊浏览、筛选和整理照片库。支持人脸识别分组、眨眼检测、连拍分组优选、感知哈希去重、自然语言语义搜索、地理地图与时间线浏览。全部计算在本机进行，无云端、无账号、无 API key；GPU 可自动检测且为可选，CPU 可运行大部分功能，编辑操作需 edition 密码。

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

- 9 维度照片评分与 30+ 内容分类加权打分
- 人脸识别、眨眼检测与连拍/相似照片分组优选
- 基于嵌入的自然语言语义搜索照片
- MCP 端点允许助手以令牌检索与整理照片库

## 适用场景

- 从大量本地照片中筛选最佳照片并剔除连拍和近似重复
- 自托管私人照片库，不上传云端
- 按人物、场景或自然语言描述查找照片
- 通过共享链接向客户交付选片与校对

## 场景标签

`语义搜索` `人脸识别` · 领域:知识与检索

## 证据(README 行号)

> L5: Facet is a local photo-analysis and culling engine. It scores each image across 9 dimensions — from aesthetic qualit
> L27: Each photo is scored across 9 dimensions: aesthetic quality, composition, face quality, eye sharpness, technical sh
> L147: - **No GPU?** Point VLM tagging, captions and critique at a remote **Ollama** or **OpenAI-compatible** server with

## 星数曲线

```mermaid
xychart-beta
    title "ncoevoet/facet 星数(近 26 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 408 --> 477
    line [413, 414, 416, 417, 421, 425, 429, 432, 434, 436, 440, 443, 445, 447, 449, 453, 457, 458, 460, 461, 463, 465, 468, 470, 471, 472]
```

2026-11-29 413 → 2026-12-28 472（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6741cbdec27b` · [字段定义](../../DATASET.md)*
