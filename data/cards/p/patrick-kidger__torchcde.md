# patrick-kidger/torchcde

⭐ 501 · Python · Apache-2.0 · 推送 2026-11-05 · [GitHub](https://github.com/patrick-kidger/torchcde) · 个人维护

**面向 PyTorch 的可微分 CDE 求解库：构建不规则时间序列的 Neural CDE 模型**

提供可在 GPU 上运行的受控微分方程（CDE）可微分求解器，支持直接反传与伴随方法反传（后者节省内存）。主要用途是构建 Neural CDE 模型处理任意不规则采样、含缺失值的时间序列。核心 API 为 cdeint 函数，配套三种插值方案（Hermite 三次样条、线性、矩形插值）从离散数据构造连续控制路径；求解后端可选 torchdiffeq 或 torchsde。依赖 PyTorch >=1.7。作者声明新项目建议改用其后续项目 Diffrax，本库定位为研究原型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- cdeint 可微分 CDE 求解器，GPU 支持，伴随反传节省内存
- 三种插值方案处理不规则采样、变长输入与缺失值（NaN 表示）
- 后端可选 torchdiffeq 或 torchsde，kwargs 透传其求解器配置
- 支持 CDE 堆叠与 log-ODE 方法的 logsignature 计算

## 适用场景

- 训练 Neural CDE 模型做不规则时间序列分类
- 在线预测场景下按时间到达的数据因果建模
- 处理变长、缺失值的时间序列而不改动模型代码

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6: This library provides differentiable GPU-capable solvers for controlled differential equations (CDEs). Backpropagati
> L8: In particular this allows for building Neural Controlled Differential Equation models, which are state-of-the-art mo

## 星数曲线

```mermaid
xychart-beta
    title "patrick-kidger/torchcde 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 497 --> 502
    line [498, 499, 500, 501, 501]
```

2026-12-03 498 → 2026-12-26 501（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `63d277667449` · [字段定义](../../DATASET.md)*
