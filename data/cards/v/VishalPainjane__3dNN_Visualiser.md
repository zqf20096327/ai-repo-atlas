# VishalPainjane/3dNN_Visualiser

⭐ 10 · TypeScript · MIT · 推送 2025-12-23 · [GitHub](https://github.com/VishalPainjane/3dNN_Visualiser) · [官网](https://threednn-visualiser.onrender.com/) · 个人维护

**将深度学习模型结构渲染为可交互 3D 图的可视化工具**

Web 端神经网络架构可视化工具：读取 PyTorch、ONNX、Keras/TF、TensorFlow SavedModel、SafeTensors 及自有 .nn3d 格式的模型文件，将层级结构渲染为 3D 几何体，支持旋转/缩放/点击查看层参数，提供分层、力导向、环形、层级四种布局算法。前端基于 React 与 3D 渲染库，后端为 Python FastAPI，用于解析 PyTorch 等带图结构的模型；附 Python 导出器可将模型转为 .nn3d 格式。可通过在线 demo 直接拖拽使用，也可 Docker 部署或本地开发运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 ONNX/PyTorch/Keras/TF/SafeTensors/.nn3d 等模型格式
- 四种布局算法与多边缘渲染样式（直线/贝塞尔/3D 管线/箭头）
- 提供 Python 导出器与 FastAPI 后端 REST API
- 提供在线 demo，拖拽模型文件即可使用

## 适用场景

- 可视化检查自己训练的 CNN/Transformer 模型结构
- 教学或汇报时用 3D 图展示网络架构
- 将 PyTorch/ONNX 模型转为 .nn3d 格式做离线查看

## 场景标签

 · 领域:深度学习开发工具/可视化

## 证据(README 行号)

> L54: - **Python Exporters** → Convert PyTorch, ONNX, and Keras models to `.nn3d` format
> L104: ## Supported Model Formats
> L209: ├── backend/                 # Python FastAPI backend

## 星数曲线

```mermaid
xychart-beta
    title "VishalPainjane/3dNN_Visualiser 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bf26e4616352` · [字段定义](../../DATASET.md)*
