# Przemyslaw11/BeyondBackpropagation

⭐ 16 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/Przemyslaw11/BeyondBackpropagation) · [官网](https://arxiv.org/abs/2511.01061) · 组织维护

**无反向传播深度学习算法的硬件实测基准研究代码库**

实现并基准测试三种无反向传播学习算法（Forward-Forward、Cascaded Forward、Mono-Forward），在 NVIDIA A100 上通过 NVML 以 5 Hz 采样记录功耗、利用率与内存，与同预算调优的 BP 基线在 MNIST、Fashion-MNIST、CIFAR-10/100 上对近 1000 次运行做对比；提供预注册的后续实验（G1/W1/G2）、消融阶梯分析脚本与实验配置目录，结果表格由发布的分析脚本生成。面向复现该研究或研究前向学习算法的科研人员。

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

- 实现 FF、CaFo、Mono-Forward 三种 forward-only 算法及 BP 基线
- NVML 5 Hz 硬件实测能耗、功耗、内存与 CO₂e 数据
- 预注册实验协议（prereg/）与冻结分析输出（analysis/）
- 提供消融阶梯与逐配置实验配置文件

## 适用场景

- 复现论文中的能耗与精度对比实验
- 在自己的架构上运行 forward-only 学习算法
- 获取逐运行的能耗/内存测量记录做二次分析

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L31: Backpropagation (BP) keeps every activation in memory until a global backward sweep consumes it.
> L34: hardware: across almost 1000 runs on MNIST, Fashion-MNIST, CIFAR-10 and CIFAR-100, every run is
> L43: |Mono-Forward (MF)|no|layer-local cross-entropy through learned projections|MLPs|

## 星数曲线

```mermaid
xychart-beta
    title "Przemyslaw11/BeyondBackpropagation 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `48ba255c7eec` · [字段定义](../../DATASET.md)*
