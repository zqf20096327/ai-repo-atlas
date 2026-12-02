# smartlegionlab/name-gender-classifier-neural-network

⭐ 4 · JavaScript · BSD-3-Clause · 推送 2026-11-27 · [GitHub](https://github.com/smartlegionlab/name-gender-classifier-neural-network) · [官网](https://smartlegionlab.github.io/interactive/name-gender-classifier-neural-network.html) · 组织维护

**浏览器端纯 JS 神经网络：从俄/英姓名猜测性别**

从零用纯 JavaScript 手写的交互式姓名性别分类器：实现完整训练管线（前向传播、误差反向传播、mini-batch SGD），网络结构为 2,746 稀疏特征输入 → 48 隐藏神经元 → 1 输出，输入经西里尔字母转拉丁归一化到 27 字母表，支持俄语、英语及音译姓名。内置约 750 个姓名训练数据，可在浏览器中添加自定义样本、实时查看损失曲线与神经元可视化，并以 JSON 导入导出训练好的模型。面向学习者与教育演示场景，需通过本地 HTTP 服务器运行。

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

- 纯 JavaScript 从零实现反向传播与 mini-batch SGD，无构建步骤
- 2,746 稀疏特征输入，覆盖字母位置、首字母、尾部 n-gram、父称模式等
- 浏览器内实时可视化：激活特征、隐藏神经元、输出置信度与 F/M 仪表
- 模型以 JSON 文件导出/导入

## 适用场景

- 演示姓名拼写模式到性别的机器学习分类
- 在浏览器中交互式训练并补充自己的样本
- 教学场景讲解神经网络训练过程与验证集划分

## 场景标签

 · 领域:机器学习/教育演示

## 证据(README 行号)

> L17: An interactive **Name Gender Classifier** - a real neural network written from scratch in pure JavaScript (an upgra
> L27: This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, we

## 星数曲线

```mermaid
xychart-beta
    title "smartlegionlab/name-gender-classifier-neural-network 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `92f38641715d` · [字段定义](../../DATASET.md)*
