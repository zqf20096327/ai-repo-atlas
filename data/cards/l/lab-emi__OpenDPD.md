# lab-emi/OpenDPD

⭐ 186 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/lab-emi/OpenDPD) · [官网](https://www.tudemi.com) · 组织维护

**面向射频工程师的功放建模与数字预失真 PyTorch 训练框架**

由 TU Delft EMI Lab 开发的端到端 PA 建模与 DPD 训练框架：支持生成/导入 I/Q 配对数据、训练 PA 行为模型、级联训练数字预失真器，并导出预失真 I/Q 信号用于实测验证。提供三种使用入口：浏览器/本地的 Studio 引导界面（GUI）、Headless CLI 与 Python API，共用同一训练核心；附 DPD Arena 标准化基准与量化训练指南。README 明示仿真结果需物理测量才能确立实测线性化性能。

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

- PA 建模→DPD 训练→导出 I/Q 的完整工作流
- Studio GUI、Headless CLI 与 Python API 三种入口共用训练核心
- DPD Arena 基准：23 个条目经冻结 TRes-GRU PA 统一评分
- 贡献入口开放：可提交骨干网络、预训练模型与实测 PA 数据集

## 适用场景

- 训练功放行为模型并评估其在留出数据上的预测精度
- 训练数字预失真器并导出 I/Q 信号供实测实验
- 用信号发生器与 Virtual PA 库合成配对数据集
- 在统一基准上对比不同 DPD 模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L19: OpenDPD is a PyTorch framework for power amplifier (PA) modeling and digital predistortion (DPD), developed by the 
> L75: |2. Model the PA|Train a behavioral model, then test it on held-out data.|How closely it predicts the dataset respo
> L104: If you use OpenDPD in research, cite the OpenDPD paper. BibTeX and related papers · CITATION.cff

## 星数曲线

```mermaid
xychart-beta
    title "lab-emi/OpenDPD 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-04", "2026-12-26"]
    y-axis "stars" 183 --> 187
    line [184, 185, 186, 186]
```

2026-11-27 184 → 2026-12-26 186（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `86adb7e48200` · [字段定义](../../DATASET.md)*
