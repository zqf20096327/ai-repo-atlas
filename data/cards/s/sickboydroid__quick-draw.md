# sickboydroid/quick-draw

⭐ 14 · Python · 推送 2026-12-25 · [GitHub](https://github.com/sickboydroid/quick-draw) · [官网](https://sickboydroid.github.io/quick-draw/) · 个人维护

**浏览器实时涂鸦识别演示：手绘草图在线分类**

基于 TensorFlow 训练的密集网络涂鸦分类器：输入 64×64 灰度草图，经三层 ReLU 密集层输出 11 类概率，训练采用 Adam、L2 正则与早停。浏览器演示用 JavaScript 实现矩阵乘法、ReLU 与 softmax，加载导出的二进制权重在本地运行，无需模型服务器。附带数据集下载脚本与训练 notebook，可自行训练并重新导出权重到网页演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器本地推理，权重以二进制文件加载，无需模型服务器
- 训练数据来自 Google Quick, Draw! 数据集（30 类、约 462 万张图）
- 提供数据下载脚本与 Jupyter 训练 notebook，可重训并导出到网页
- 画布支持鼠标与触摸输入，实时更新前五预测类别

## 适用场景

- 在浏览器中实时识别涂鸦并查看各类别概率
- 作为 TensorFlow 训练到浏览器部署的学习项目参考
- 复用下载脚本构建自定义类别的草图数据集

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: I built this while learning neural networks with TensorFlow. The idea was to take a simple dense classifier beyond a
> L17: - The browser demo uses the same trained weights, exported as a small binary file. Matrix multiplication, ReLU and 

## 星数曲线

```mermaid
xychart-beta
    title "sickboydroid/quick-draw 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 3 --> 15
    line [4, 13, 14, 14]
```

2026-12-20 4 → 2026-12-26 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7a7568305e87` · [字段定义](../../DATASET.md)*
