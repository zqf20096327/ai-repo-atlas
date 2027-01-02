# vanderoost/net.c

⭐ 6 · C · MIT · 推送 2026-12-06 · [GitHub](https://github.com/vanderoost/net.c) · [官网](https://vanderoost.com/articles/2026/11/30/coding-a-neural-network-in-c/) · 个人维护

**纯 C 语言手写的神经网络实现库，含 MNIST 示例**

一个以 C 语言从零手写的神经网络实现库。README 说明依赖 bash、curl、gunzip 用于下载 MNIST 数据集，即以 MNIST 数据作为示例输入。配套博客文章讲解编写动机，并附三段视频记录前向传播与梯度估计、反向传播推导、随机浮点数生成等实现过程。README 未说明构建方式、接口与许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C 语言实现的神经网络
- 使用 MNIST 数据集（bash/curl/gunzip 下载）
- 附配套博客文章与三段实现过程视频

## 适用场景

- 阅读 C 源码学习神经网络的手写实现过程
- 在 MNIST 数据集上运行该网络

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Hand crafted neural network implementation in C.
> L7: For downloading the MNIST dataset:

## 星数曲线

```mermaid
xychart-beta
    title "vanderoost/net.c 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-21 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `aef37389bafc` · [字段定义](../../DATASET.md)*
