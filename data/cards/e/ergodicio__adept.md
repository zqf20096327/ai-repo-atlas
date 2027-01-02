# ergodicio/adept

⭐ 40 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ergodicio/adept) · 组织维护

**基于 JAX 的可微分等离子体输运求解器库**

ADEPT 是用 JAX 编写、通过 diffrax 做时间积分的等离子体输运求解器集合，模拟全链路可微分，可在 CPU 或 GPU 上运行。提供 vlasov-1d/2d、vfp-1d、envelope-2d、lpse-2d、pic-1d、tf-1d 等 11 类求解器入口，配置由 configs/ 下 YAML 文件驱动。支持通过 Ergodic Tracker 或 MLflow 跟踪运行，可断点续跑；也可嵌入神经网络训练管线利用可微分模拟。安装依赖 uv 与 Python 3.11+。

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

- 11 类 Vlasov/VFP/PIC/双流体/激光等离子体求解器，YAML 配置驱动
- 基于 JAX+diffrax 的端到端可微分模拟，CPU/GPU 均可运行
- 支持 Ergodic Tracker 与 MLflow 两种实验跟踪后端
- 可嵌入神经网络训练管线利用可微分模拟

## 适用场景

- 运行 1D/2D Vlasov-Poisson/Maxwell 等动理学模拟
- 训练神经网络学习驱动等离子体系统的 forcing 函数
- 在 MLflow 或 Ergodic Tracker 中跟踪参数扫描实验

## 场景标签

 · 领域:科研计算/等离子体物理

## 证据(README 行号)

> L10: The solvers are written in JAX and time-integrated with
> L98: There are other ways to use ADEPT, notably as part of a neural network training pipeline that leverages

## 星数曲线

```mermaid
xychart-beta
    title "ergodicio/adept 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 37 --> 41
    line [38, 40, 40]
```

2026-12-03 38 → 2027-01-02 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `811deca85509` · [字段定义](../../DATASET.md)*
