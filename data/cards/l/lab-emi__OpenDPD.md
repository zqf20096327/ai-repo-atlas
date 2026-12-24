# lab-emi/OpenDPD

⭐ 186 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/lab-emi/OpenDPD) · [官网](https://www.tudemi.com) · 组织维护

**面向射频工程师的功放建模与数字预失真 PyTorch 框架**

TU Delft EMI 实验室开发的端到端框架，用于功率放大器（PA）行为建模与数字预失真（DPD）训练，基于 PyTorch 构建。提供三种使用方式：浏览器版或本地版 OpenDPD Studio 图形界面（含信号生成器、虚拟 PA、四步工作流、DPD Arena 基准），Headless CLI，以及 Python API。训练核心用实测 PA 数据；结果导出预失真 I/Q 信号，但基于 PA 模型的评估属仿真，实测线性化性能需另行物理测量验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PA 建模 → DPD 训练 → 测试导出四步工作流
- Studio/CLI/Python API 三种接口共用同一训练核心
- DPD Arena 基准：基于 APA_200MHz_b 数据的参数量-性能扫描与 Pareto 图
- 支持导入用户自有实测 I/Q 数据集

## 适用场景

- 对功率放大器训练行为模型与数字预失真器
- 在 DPD Arena 基准上对比不同 DPD 配置的复杂度与线性化指标
- 导入自有实测 I/Q 数据复现论文或评估自定义 backbone
- 导出预失真 I/Q 信号用于后续台架测量实验

## 场景标签

 · 领域:射频/无线通信 DSP

## 证据(README 行号)

> L19: OpenDPD is a PyTorch framework for power amplifier (PA) modeling and digital predistortion (DPD), developed by the 
> L61: Studio 2.3 adds **DPD Arena** with Rank, Submit and Rules pages. The benchmark uses only **APA_200MHz_b**. Compare 
> L77: |2. Model the PA|Train a behavioral model, then test it on held-out data.|How closely it predicts the dataset respo

## 星数曲线

```mermaid
xychart-beta
    title "lab-emi/OpenDPD 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-24"]
    y-axis "stars" 182 --> 187
    line [183, 184, 185, 186, 186]
```

2026-11-25 183 → 2026-12-24 186（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3e7fbc743011` · [字段定义](../../DATASET.md)*
