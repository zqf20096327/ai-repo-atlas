# upb-lea/mag-net-hub

⭐ 22 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/upb-lea/mag-net-hub) · 组织维护

**给电力电子工程师提供 MagNet 挑战赛认证磁元件模型工具包**

统一接口托管 MagNet Challenge 2023 与 2025 的认证磁元件模型：损耗模型接受周期 B 波形、频率、温度与材料，输出功率损耗标量及可选 H 波形；序列模型由过去 B/H 样本窗口加未来 B 序列预测未来 H 序列。模型以已训练系数的可执行代码分发，项目本身不含训练流程。仅支持稳态、无变化直流偏置；训练数据来自固定尺寸环形铁氧体测量。通过 pip 或源码安装，支持 uv 依赖管理。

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

- 统一 API 托管两届 MagNet Challenge 共 5 个认证模型
- 损耗模型支持 15 种铁氧体材料
- 序列模型接受任意长度波形，固定 16 MHz 采样率假设
- 训练范围外自动发出 OutOfTrainingRangeWarning

## 适用场景

- 电力变换器设计中补充数据手册估算磁芯损耗
- 从 B/H 波形数据预测未来 H 序列
- 按材料与模型键快速调用认证模型对比结果

## 场景标签

 · 领域:电力电子/磁性元件建模

## 证据(README 行号)

> L6: This repository provides a unified interface for certified magnetic component models from both the MagNet Challenge 
> L9: - **Loss models** accept a periodic $B$ waveform, frequency, temperature, and material to produce a scalar power los
> L60: Models are provided as executable code with readily trained coefficients.

## 星数曲线

```mermaid
xychart-beta
    title "upb-lea/mag-net-hub 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-24 22 → 2026-12-23 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `844ada2ef3db` · [字段定义](../../DATASET.md)*
