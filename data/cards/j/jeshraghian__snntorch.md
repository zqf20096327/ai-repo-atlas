# jeshraghian/snntorch

⭐ 2,114 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/jeshraghian/snntorch) · [官网](https://snntorch.readthedocs.io/en/latest/) · 个人维护

**基于 PyTorch 的脉冲神经网络梯度训练 Python 库**

snnTorch 是在 PyTorch 上执行脉冲神经网络（SNN）基于梯度学习的 Python 包，将脉冲神经元模型作为递归激活单元嵌入 PyTorch 框架，支持全连接层、卷积层等结构。组件包含脉冲神经元库、spikegen 数据转换、functional 损失与正则化、surrogate 代理梯度、spikeplot 可视化、export/import_nir 跨 SNN 库导出导入等。神经元以递归函数表示，无需存储全系统膜电位轨迹，可按需在 CPU 训练，加载到 CUDA 后获得 GPU 加速。通过 pip/conda/source 安装，附带 Colab 教程系列。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 脉冲神经元库深度集成 PyTorch autograd，可与 nn.Sequential 组合使用
- spikegen 脉冲编码、surrogate 代理梯度、functional 损失/正则化等模块
- 通过 NIR 与其他 SNN 库互导（export_nir/import_nir）
- 递归函数表示神经元模型，可按需在 CPU 训练小/大网络

## 适用场景

- 在 PyTorch 中搭建并训练脉冲神经网络模型
- 将神经形态数据编码为脉冲序列并可视化
- 把训练好的 SNN 导出为 NIR 格式供其他库使用
- 按教程系列系统学习 SNN 训练原理

## 场景标签

 · 领域:机器学习/神经形态计算

## 证据(README 行号)

> L27: snnTorch is a Python package for performing gradient-based learning with spiking neural networks.
> L50:  - a spiking neuron library like torch.nn, deeply integrated with autograd

## 星数曲线

```mermaid
xychart-beta
    title "jeshraghian/snntorch 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2075 --> 2117
    line [2078, 2095, 2097, 2099, 2100, 2101, 2102, 2103, 2104, 2105, 2106, 2107, 2109, 2108, 2109, 2111, 2112, 2114, 2112, 2114, 2114]
```

2026-11-07 2,078 → 2026-12-07 2,114（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `e30cd8064f04` · [字段定义](../../DATASET.md)*
