# Vincentqyw/image-matching-webui

⭐ 1,317 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Vincentqyw/image-matching-webui) · [官网](https://huggingface.co/spaces/Realcat/image-matching-webui) · 个人维护

**集成 40+ 图像匹配算法的 Gradio 工作台与 API**

提供交互式 Gradio 工作台、Python SDK 及 FastAPI/Ray Serve REST API，运行和对比 40 余种稀疏、半稠密与稠密图像匹配算法（66+ 预设），涵盖 DISK+LightGlue、SuperPoint+LightGlue、RoMa、LoFTR、MASt3R 等。支持 RANSAC 几何验证与单应/基础矩阵估计、GPU/CPU LRU 模型缓存避免 OOM。可通过 pip、源码或 Docker 安装，要求 Python 3.10–3.12，并提供 CLI 与 Hugging Face 在线 Demo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一界面运行与对比 40+ 稀疏/半稠密/稠密匹配算法（66+ 预设）
- Python SDK 与 FastAPI/Ray Serve REST API（/v1/match 等端点）
- OpenCV/poselib 几何验证、单应估计与 GPU/CPU LRU 模型缓存
- CLI、Docker Compose 与 Hugging Face ZeroGPU 在线 Demo

## 适用场景

- 为 SLAM/三维重建挑选合适的图像匹配算法
- 通过 REST API 批量计算两幅图像的特征点匹配
- 教学中对比经典 SIFT 与深度学习匹配器的效果

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L21: **Image Matching WebUI (`imcui`)** provides an interactive Gradio workbench, Python SDK, and FastAPI / Ray Serve RE
> L24: - **Unified Model Zoo**: Compare sparse pipelines (`DISK + LightGlue`, `SuperPoint + LightGlue`, `ALIKED + LightGlu

## 星数曲线

```mermaid
xychart-beta
    title "Vincentqyw/image-matching-webui 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-24"]
    y-axis "stars" 1311 --> 1320
    line [1312, 1313, 1314, 1315, 1316, 1317, 1316, 1317, 1319, 1318, 1317, 1317]
```

2026-11-25 1,312 → 2026-12-24 1,317（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `217c22a1621e` · [字段定义](../../DATASET.md)*
