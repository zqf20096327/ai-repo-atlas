# oyedelemartins480-lab/neural-net-from-scratch

⭐ 3 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/oyedelemartins480-lab/neural-net-from-scratch) · 个人维护

**NumPy 从零实现的前馈神经网络：学习识别手写数字**

纯 NumPy 实现的神经网络教学项目：手动写矩阵乘法、反向传播与 Adam 优化器，在 1,437 条手写数字数据上训练并预测，另附双螺旋分离的可视化示例。项目强调梯度正确性——测试对每个权重做数值扰动并与反向传播结果比对，另有单层无法学 XOR 的验证。安装为 git clone 后 pip install -e .，MIT 许可。明确不含卷积、GPU 与自动微分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 NumPy 手写 Dense 层、ReLU、Softmax、损失与 Adam 优化器
- 逐权重的数值梯度检查测试，验证反向传播正确性
- 单层 vs 双层学 XOR 的演示，说明隐藏层作用
- 双螺旋与手写数字两个可运行示例脚本

## 适用场景

- 从零理解反向传播的实现细节
- 用梯度检查验证自己的反向传播代码是否正确
- 修改超参数（学习率、隐藏单元数）观察训练行为变化

## 场景标签

`教程课程` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L11: Give it 1,437 handwritten digits and it learns to read:
> L42: |`network.py`|Softmax, the loss, the Adam optimiser, the training loop|
> L65: net.predict(new_x)

## 星数曲线

```mermaid
xychart-beta
    title "oyedelemartins480-lab/neural-net-from-scratch 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-12-18 4 → 2027-01-01 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ad2aee55ce34` · [字段定义](../../DATASET.md)*
