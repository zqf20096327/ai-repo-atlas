# smartlegionlab/rgb-color-name-guesser-neural-network

⭐ 4 · JavaScript · BSD-3-Clause · 推送 2026-11-27 · [GitHub](https://github.com/smartlegionlab/rgb-color-name-guesser-neural-network) · [官网](https://smartlegionlab.github.io/interactive/rgb-color-name-guesser-neural-network.html) · 组织维护

**浏览器内从零实现的 MLP，实时命名任意 RGB 颜色**

一个纯 JavaScript 交互式应用，手写实现完整训练流程（前向传播、反向传播、SGD/Adam 权重更新），将归一化 R/G/B 输入映射到 12 个颜色类别的 softmax 输出。数据集在加载时合成生成（约 2,000 个样本），训练到约 100% 准确率后自动冻结；支持滑杆实时预测并显示置信度、用户手动添加样本、损失曲线与神经元可视化，以及训练后模型以 JSON 导出/导入。运行方式为通过任意静态 HTTP 服务器托管仓库目录，无需构建步骤、包管理器或联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 JavaScript 从零实现 MLP：sigmoid、反向传播、mini-batch SGD/Adam
- 加载时合成数据集，训练至约 100% 准确率后自动停止
- 滑杆实时预测、神经元/权重可视化、置信度条
- 训练后模型以 JSON 文件导出/导入

## 适用场景

- 在浏览器里交互式演示神经网络如何学习颜色命名
- 教学场景中展示反向传播与训练过程可视化
- 离线环境下运行无需构建和依赖的机器学习演示

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L17: An interactive **RGB Color Name Guesser** - a from-scratch multilayer perceptron in pure JavaScript that learns to 
> L27: This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, we

## 星数曲线

```mermaid
xychart-beta
    title "smartlegionlab/rgb-color-name-guesser-neural-network 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-04"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-04 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `11057d30bed4` · [字段定义](../../DATASET.md)*
