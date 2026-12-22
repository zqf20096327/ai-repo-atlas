# dwave-examples/image-generation

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/dwave-examples/image-generation) · 组织维护

**用量子-经典混合模型生成 MNIST 手写数字图像的示例**

D-Wave 提供的机器学习示例：在 MNIST 数据集上训练离散变分自编码器（DVAE），其自旋二元潜空间由图受限玻尔兹曼机（GRBM）建模，在 QPU 上学习耦合与偏置并通过采样生成 28x28 手写数字图像；编码器/解码器为 PyTorch 神经网络，训练损失由 MSE、MMD 与 NLL 三项组成。以 Dash Web 应用形式交付，需配置 Leap 量子云服务访问后运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合量子-经典架构：GRBM 先验在 QPU 上采样生成图像
- MSE+MMD+NLL 三项损失训练离散变分自编码器
- Dash Web 界面配置问题并提交至量子求解器
- 支持 devcontainer 环境免安装运行

## 适用场景

- 学习如何把自编码器潜空间映射到量子 QPU 采样
- 演示量子机器学习在 MNIST 图像生成上的完整流程
- 作为 D-Wave Leap 求解器的入门示例工程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: This example showcases the use of hybrid quantum-classical machine learning architectures in the
> L14: of spin strings arising from encoding the input data into the binary latent space. New data is then

## 星数曲线

```mermaid
xychart-beta
    title "dwave-examples/image-generation 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-23 27 → 2026-12-22 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `60eb151576cf` · [字段定义](../../DATASET.md)*
