# brucefan1983/GPUMD

⭐ 884 · Cuda · 推送 2027-01-01 · [GitHub](https://github.com/brucefan1983/GPUMD) · [官网](https://gpumd.org/dev) · 组织维护

**面向科研人员的 GPU 分子动力学模拟与机器学习势训练工具**

GPUMD 在单个或多个 GPU 上运行分子动力学模拟，支持经验势与机器学习势。包含三个主程序：gpumd 做动力学与静态计算，nep 训练并预测神经演化势（NEP），nesk 训练 NeSK 紧束缚模型并预测能带。Linux 上需安装 CUDA 工具包、C++ 编译器和 GNU Make，从源码编译构建；按 GPU 计算能力设置 CUDA_ARCH。附带示例、势文件、NEP 数据集与 CPU 版 NEP 实现，并要求引用对应方法论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 上运行经验势与机器学习势的分子动力学模拟
- NEP 神经演化势训练与预测程序，含 CPU 实现
- NeSK 紧束缚模型训练与能带预测
- 分发热输运、路径积分、冲击压缩等方法与引用文献

## 适用场景

- 用机器学习势模拟材料在指定温度下的动力学行为
- 训练 NEP 势模型并用独立示例做预测
- 计算二维材料的热输运性质

## 场景标签

`科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L7: GPUMD runs molecular dynamics simulations on one or more GPUs using empirical and machine-learned interatomic potent
> L16: |`nep`|NEP training and prediction|`nep.in`, `train.xyz` and, for prediction, `nep.txt`|PbTe training and predictio

## 星数曲线

```mermaid
xychart-beta
    title "brucefan1983/GPUMD 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 875 --> 885
    line [876, 877, 879, 881, 882, 881, 882, 883, 884, 884]
```

2026-12-03 876 → 2027-01-02 884（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e7b54efbfa0a` · [字段定义](../../DATASET.md)*
