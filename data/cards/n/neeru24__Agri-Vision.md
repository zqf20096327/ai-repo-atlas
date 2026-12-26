# neeru24/Agri-Vision

⭐ 26 · Jupyter Notebook · MIT · 推送 2026-12-09 · [GitHub](https://github.com/neeru24/Agri-Vision) · [官网](https://agri-vision-3.onrender.com/) · 个人维护

**为农民与研究者分析棉花作物生长阶段与健康状况**

基于深度学习与计算机视觉的棉花作物分析系统：对上传的作物图像检测生长阶段（棉花 5 个阶段）、识别病害（蚜虫、细菌性枯萎病等 8 类），输出置信度分数、农事建议与结合天气数据的产量估算。技术栈为 Flask + PyTorch + OpenCV + Ultralytics，使用 YOLOv8 做生长阶段预测、ResNet50 做病害分类，并提供 Grad-CAM 热力图解释。支持棉花、番茄、土豆三种作物，提供 Web 界面与 REST API，可 Docker 部署或本地 Python 运行。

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

- YOLOv8 生长阶段预测 + ResNet50 病害分类，附模型指标
- Grad-CAM 热力图可视化病害分类依据
- REST API /api/analyze 支持传入经纬度与田地面积
- 结合 OpenWeather 天气数据计算产量估算乘数

## 适用场景

- 上传棉田照片判断棉铃所处生长阶段以安排采收
- 识别番茄叶片病害并获取处理建议
- 通过 API 将作物分析集成到农业管理系统

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: Agri-Vision is an AI-powered system that analyzes cotton crop images to determine growth stages and health condition
> L26: Agri-Vision uses deep learning and computer vision techniques to:
> L44: - 🌐 **Web Interface** (Flask-based)

## 星数曲线

```mermaid
xychart-beta
    title "neeru24/Agri-Vision 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-17", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-27 25 → 2026-12-26 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1233dc501f99` · [字段定义](../../DATASET.md)*
