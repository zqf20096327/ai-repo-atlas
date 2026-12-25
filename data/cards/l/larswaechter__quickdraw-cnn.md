# larswaechter/quickdraw-cnn

⭐ 15 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/larswaechter/quickdraw-cnn) · [官网](https://larswaechter.de/recognizing-hand-drawn-doodles/) · 个人维护

**识别手绘涂鸦的 CNN 及配套 Web 绘图应用**

基于 Keras 的卷积神经网络，使用 Google Quick, Draw! 数据集训练，对 345 个类别的 28×28 灰度手绘图进行识别，模型导出为 TensorFlow Lite。配套 FastAPI Web 应用：用户在 p5.js 画布上绘制，后端 /transform 端点用 Pillow 裁剪并缩放到 28×28，浏览器端通过 TensorFlow.js 运行模型并显示 top 3 预测。训练通过 Jupyter notebook 完成，需 Python 3.12+。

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

- 345 类别 Quick, Draw! 数据集训练的 CNN
- 导出 TensorFlow Lite 并在浏览器端用 TensorFlow.js 推理
- FastAPI 后端提供图像预处理 /transform 端点
- Jupyter notebook 完成数据下载、训练与模型导出

## 适用场景

- 在网页上手绘涂鸦并实时获得识别结果
- 复用 notebook 在新类别上重新训练模型
- 学习 CNN 从训练到浏览器端部署的完整流程

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: A convolutional neural network that recognizes hand-drawn doodles, trained on Google's Quick, Draw! dataset, plus a 
> L11: 1. **Training** (`cnn/`): a Keras CNN is trained on 28×28 grayscale images of 345 categories (up to 1,200 recognize
> L14: 4. **Inference**: the browser runs the `.tflite` model with TensorFlow.js and shows the top 3 predictions.

## 星数曲线

```mermaid
xychart-beta
    title "larswaechter/quickdraw-cnn 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-21 15 → 2026-12-25 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1f41dded4871` · [字段定义](../../DATASET.md)*
