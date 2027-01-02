# Febrianggi/CNN-Implementer

⭐ 4 · HTML · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Febrianggi/CNN-Implementer) · [官网](https://febrianggi.github.io/CNN-Implementer/) · 个人维护

**浏览器内逐层可视化小型 CNN 的交互式教学面板**

一个静态网页仪表盘，展示训练好的小型 CNN 对单张图像逐层处理的过程：真实特征图、卷积核与类别概率可在浏览器内实时计算（约 40 行 JavaScript 前向传播，与 Keras 概率误差在 1e-6 内）。支持在 CIFAR-10 与 Fashion-MNIST 两个数据集、8 种优化器训练的模型间切换，并可在同一受控协议下对比 MLP、CNN 与预训练 EfficientNetV2B0 三种架构。无服务器：CNN 前向在浏览器运行，上传图像不离开本地；EfficientNet 经 ONNX Runtime Web 加载。面向学习 CNN 原理的学生与爱好者，可上传自带标注数据做浏览器内评估并导出 CSV。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内实时计算 CNN 前向传播，逐层展示特征图与卷积核
- 同一数据切分与配对种子下对比 MLP/CNN/预训练 EfficientNetV2B0 与 8 种优化器
- 上传自带标注图像（ZIP/文件夹/labels.csv）在浏览器内评估并导出指标
- 纯静态页面托管于 GitHub Pages，上传文件不离开本地

## 适用场景

- 学习 CNN 各层对图像的实际作用时逐层查看特征图
- 对比不同优化器与架构在同一图像上的预测差异
- 用自己的标注图像集在浏览器内测试模型并导出混淆矩阵

## 场景标签

 · 领域:机器学习教育/可视化

## 证据(README 行号)

> L15: A CNN is often explained with diagrams of boxes and arrows. This page shows the real thing: actual feature maps and
> L9: There is no server: the CNN runs in your browser, and nothing you upload leaves your computer. The other models' tes
> L78: - **The browser does the CNN math.** The forward pass is re-implemented in about 40 lines of JavaScript. Its probab

## 星数曲线

```mermaid
xychart-beta
    title "Febrianggi/CNN-Implementer 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `844db9938b8d` · [字段定义](../../DATASET.md)*
