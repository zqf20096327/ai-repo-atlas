# b-tapia-morales/FuzzySharper

⭐ 13 · C# · MIT · 推送 2026-11-04 · [GitHub](https://github.com/b-tapia-morales/FuzzySharper) · 个人维护

**C# 模糊专家系统构建库：组合式推理引擎**

面向 .NET 开发者的模糊逻辑推理库，通过显式组合规则、命题、算子、蕴涵方法等独立组件构建模糊专家系统，不强制单一推理模型。提供三角/梯形/高斯等 8 类隶属函数、语言变量与语言基、工作记忆（支持 CSV 导入事实）、Mamdani 风格模糊集规则与 Sugeno 风格泛函规则。以 NuGet 包分发，按 Kernel/Knowledge/Reasoning 等子包拆分，可单独引用。需 .NET SDK 10。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 类内置隶属函数，支持自定义函数类型扩展
- Mamdani 与 Sugeno 两种规则风格
- 工作记忆支持数值/枚举事实及 CSV 批量导入
- 主包拆分为 Kernel/Knowledge/Reasoning 等可独立引用的子包

## 适用场景

- 用 C# 构建基于模糊规则的推理/控制系统
- 从 CSV 数据初始化领域状态做规则推理
- 组合自定义隶属函数与规则风格搭建专家系统

## 场景标签

 · 领域:人工智能/模糊推理

## 证据(README 行号)

> L5: Fuzzy Sharper is a library that allows you to create your own Fuzzy Expert System.
> L9: **FuzzySharper** is a fuzzy logic inference library built around explicit composition of inference components.
> L21: The library uses .NET SDK 10.

## 星数曲线

```mermaid
xychart-beta
    title "b-tapia-morales/FuzzySharper 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `924f1eaf3c23` · [字段定义](../../DATASET.md)*
