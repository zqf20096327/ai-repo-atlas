# borealisalastor-byte/ai-vision-lab

⭐ 91 · Python · 推送 2026-12-08 · [GitHub](https://github.com/borealisalastor-byte/ai-vision-lab) · [官网](https://borealisalastor-byte.github.io/ai-vision-lab/) · 个人维护 · 中文 README

**浏览器端服装图像分类 demo 与 Fashion-MNIST 基准复现工程**

在 Fashion-MNIST 上对比三个经典 ML 基线（逻辑回归/SVM/随机森林）与三个 CNN 变体（基础/微调/SE 注意力）及 TTA 集成，同一 10,000 张测试集评估，含混淆矩阵、逐类 F1 与错误分析。浏览器 demo 将 3.4 MB ONNX 模型通过 ONNX Runtime Web 在本地 CPU/WebAssembly 推理，图片不上传。训练、评估、导出各阶段提供命令，ONNX 导出带与 Keras 的数值校验门槛。Windows 下需注意 venv 路径长度限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器端 ONNX Runtime Web 本地推理，无需服务器与 API key
- 3 个经典基线 + 3 个 CNN 变体 + TTA 集成在同一测试集上对比
- ONNX 导出带数值校验门槛（与 Keras 差异超 1e-4 即失败）
- 固定随机种子、验证集调参，端到端可复现

## 适用场景

- 在浏览器中上传服装照片获得分类结果
- 复现 Fashion-MNIST 上的 CNN 与经典基线对比实验
- 参考 ONNX 导出与浏览器端部署流程

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L10: A garment classifier you can actually try: upload a photo and the model runs **entirely in your browser** through O
> L17: - **Not a single-number demo.** Three classical baselines, a base CNN, a fine-tuned CNN, an SE-attention CNN, and a

## 星数曲线

```mermaid
xychart-beta
    title "borealisalastor-byte/ai-vision-lab 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 20 --> 97
    line [26, 91]
```

2026-12-07 26 → 2026-12-09 91（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `28cb2164c071` · [字段定义](../../DATASET.md)*
