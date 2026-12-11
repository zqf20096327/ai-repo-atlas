# ergodicio/adept

⭐ 38 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ergodicio/adept) · 组织维护

**科研用可微分等离子体输运模拟代码库（JAX）**

ADEPT 是基于 JAX 编写的等离子体输运模拟代码，求解器涵盖 Vlasov-Poisson/Maxwell、Vlasov-Fokker-Planck、激光等离子体包络、粒子胞元等多种动理学模型，端到端可微分，可在 CPU 或 GPU 上运行，结果记录到 MLflow。安装使用 uv 包管理器，通过 git 仓库以依赖方式引入或克隆源码开发。README 给出两个引用文献，说明其已被用于训练神经网络学习驱动力函数和桥接多物理尺度模拟中的微观-宏观差距，即可服务于机器学习与物理模拟结合的研究场景。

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

- 多种动理学与激光等离子体求解器（Vlasov/VFP/LPSE/PIC 等）
- 基于 JAX + diffrax，模拟端到端可微分
- 可在 CPU 或 GPU 上运行，runs 记录到 MLflow
- 可作为依赖引入，也可接入神经网络训练管线利用可微分模拟

## 适用场景

- 运行一维/二维 Vlasov 或 Vlasov-Fokker-Planck 动理学模拟
- 研究激光等离子体不稳定性（TPD/SRS）的包络模拟
- 把可微分模拟嵌入神经网络训练管线做物理发现

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L8: ADEPT is an **A**utomatic **D**ifferentiation **E**nabled **P**lasma **T**ransport code.
> L11: diffrax, so every simulation is differentiable end-to-end and runs on
> L18: |`vlasov-1d`|1D1V Vlasov-Poisson/Maxwell with Fokker-Planck collisions (`vlasov-1d-iaw` adds kinetic ions with Bolt

## 星数曲线

```mermaid
xychart-beta
    title "ergodicio/adept 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-12 38 → 2026-12-11 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e6a7c5345d66` · [字段定义](../../DATASET.md)*
