# ky-ji/Jump-teaching

⭐ 11 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ky-ji/Jump-teaching) · 个人维护

**AAAI 2026 噪声标签学习论文的官方 PyTorch 实现**

AAAI 2026 论文 Jump-teaching 的官方实现，针对样本选择偏差问题，基于时间分歧（Temporal Disagreement）机制，使用 Hadamard 哈希码表示类别标签。提供 CIFAR-10/100 及 Clothing1M、Food-101N、WebVision 等真实噪声数据集的复现脚本，超参数通过配置文件与命令行覆盖设置。依赖 Python 3.8+、PyTorch 1.8+ 与 CUDA 10.2+，MIT 许可，面向深度学习研究者。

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

- 基于 Hadamard 哈希码的类别标签表示，附预生成码与生成/校验脚本
- 提供 CIFAR-10/100 与 Clothing1M 等真实噪声数据集的复现脚本
- 支持 sym/asym/ins 噪声类型与多档噪声率参数

## 适用场景

- 复现论文中 CIFAR 与真实噪声数据集的实验结果
- 在噪声标签学习研究中使用或对比该算法
- 为新数据集生成 Hadamard 哈希标签码

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: Official implementation of **Jump-teaching**, accepted at **AAAI 2026**.
> L16: │   └── jumpteaching.py # Main Jump-teaching implementation

## 星数曲线

```mermaid
xychart-beta
    title "ky-ji/Jump-teaching 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-18 11 → 2026-12-23 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `28a3fd8ea4ec` · [字段定义](../../DATASET.md)*
