# yash-jha-888/aurelius

⭐ 14 · C++ · MIT · 推送 2026-11-08 · [GitHub](https://github.com/yash-jha-888/aurelius) · 个人维护

**从零用现代 C++ 实现的深度学习框架**

作者为理解 PyTorch 等库底层原理而写的 C++ 深度学习框架，各子系统（激活函数、权重初始化、优化器、损失、日志）均以独立抽象手动实现，可独立扩展替换。当前支持全连接网络、前向/反向传播、mini-batch SGD、交叉熵损失、早停与最佳检查点恢复，内置 MNIST IDX 数据解析与训练指标 CSV/JSON 记录，附带 Matplotlib/Seaborn 可视化脚本；自动微分、卷积层、CUDA 后端等仍在路线图中未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 激活/初始化/优化器/损失均为可独立替换的抽象接口
- 支持 MNIST 评测（784→128→64→10 结构，测试准确率 97.82%）
- 带时间戳实验日志、CSV 指标与 JSON 运行配置元数据
- Python 绘图脚本生成损失/准确率曲线与多 run 对比图

## 适用场景

- 学习神经网络反向传播与训练流程的底层实现
- 在 C++ 中训练全连接网络做 MNIST 类分类任务
- 以可复现方式记录并可视化训练实验指标

## 场景标签

 · 领域:机器学习/深度学习框架

## 证据(README 行号)

> L3: Aurelius is a deep learning framework written in modern C++ from first principles.
> L16: - Configurable fully connected architectures

## 星数曲线

```mermaid
xychart-beta
    title "yash-jha-888/aurelius 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-15", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-11-30 13 → 2026-12-29 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `491dd169ea96` · [字段定义](../../DATASET.md)*
