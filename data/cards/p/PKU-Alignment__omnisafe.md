# PKU-Alignment/omnisafe

⭐ 1,178 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/PKU-Alignment/omnisafe) · [官网](https://omnisafe.readthedocs.io/en/latest/) · 组织维护 · 中文 README

**安全强化学习研究框架：提供算法基准与模块化工具包**

OmniSafe 是面向安全强化学习（SafeRL）研究的框架，发表于 JMLR。它提供覆盖 On-Policy、Off-Policy、Model-Based、Offline 四类数十种算法的统一实现与基准结果，基于 torch.distributed 支持环境级与智能体级异步并行训练，并附带训练、评测、分析、渲染工具包和 CLI。要求 Python 3.8+ 与 PyTorch 1.10+，官方支持 Linux 与 macOS（M1/M2），Windows 不作官方支持。环境接入依赖 Safety-Gymnasium，也支持自定义环境接口。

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

- 数十种安全 RL 算法的统一实现与分类注册表（Primal-Dual/凸优化/惩罚函数等）
- 基于 torch.distributed 的进程级并行训练加速
- 提供各算法的基准结果与可定制环境接口
- 提供 PyPI 包、CLI 与 Google Colab 入门教程

## 适用场景

- 复现或对比论文中的安全强化学习算法
- 在自定义环境中训练带约束的策略
- 查阅 on-policy/off-policy/model-based/offline 安全 RL 基准结果

## 场景标签

`强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: OmniSafe is an infrastructural framework designed to accelerate safe reinforcement learning (RL) research.
> L25: - **Highly Modular Framework.** OmniSafe presents a highly modular framework, incorporating an extensive collection

## 星数曲线

```mermaid
xychart-beta
    title "PKU-Alignment/omnisafe 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 1177 --> 1179
    line [1178, 1178]
```

2026-12-31 1,178 → 2027-01-02 1,178（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5dc33629d312` · [字段定义](../../DATASET.md)*
