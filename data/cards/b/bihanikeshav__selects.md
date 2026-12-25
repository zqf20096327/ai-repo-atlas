# bihanikeshav/selects

⭐ 10 · Kotlin · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/bihanikeshav/selects) · [官网](http://selects.best) · 个人维护

**为旅行摄影师提供本地离线的 AI 照片筛选与管理**

面向旅行摄影后期的本地照片/视频筛选工具：读取指定文件夹后建立索引，按 14 个阶段流水线处理——模糊/曝光评分、SigLIP 2 语义嵌入与自然语言搜索、RAM++ 开放词表打标、ArcFace 人脸聚类、HyperIQA 美学评分、连拍选片、按天/地点生成故事等。所有推理在本机 ONNX Runtime 上运行，不上传照片、无账号；仅地图瓦片与模型下载需要网络。以 uv/pip 安装包或桌面 bundle 提供，含 Web UI、CLI 与 FastAPI 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地推理：SigLIP 2 搜索、RAM++ 打标、ArcFace 人脸聚类、HyperIQA 美学评分均在设备端运行
- 14 阶段索引流水线，可单阶段重跑（--pass），状态存于照片文件夹内的 SQLite 库
- 支持照片与视频：连拍睁眼选帧、视频高亮峰值、本地 faster-whisper 转录
- 桌面 bundle（无 Python 依赖）与 pip/uv/源码多种安装方式，可导出 XMP 到 Lightroom/darktable

## 适用场景

- 旅行回来把几千张照片快速筛出保留的片子
- 按人脸聚类整理人物照片并按天/地点生成游记故事
- 全离线环境下对私人照片做语义搜索和自动打标
- 把保留照片导出为 XMP 评分供 Lightroom/darktable 使用

## 场景标签

`语义搜索` `人脸识别` `图像视频处理` · 领域:知识与检索

## 证据(README 行号)

> L5: **Cull thousands of travel photos down to your keepers — locally, privately, on your own machine.**
> L46: |Discovery search|Natural-language + tag search over on-device SigLIP 2 embeddings|
> L116: **API-first**: a FastAPI backend does all the work; every client — web UI, CLI, future mobile — is

## 星数曲线

```mermaid
xychart-beta
    title "bihanikeshav/selects 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `2bff3de6c6e3` · [字段定义](../../DATASET.md)*
