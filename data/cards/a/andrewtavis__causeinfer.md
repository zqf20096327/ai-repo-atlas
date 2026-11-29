# andrewtavis/causeinfer

⭐ 65 · Python · BSD-3-Clause · 推送 2026-11-23 · [GitHub](https://github.com/andrewtavis/causeinfer) · [官网](https://codeberg.org/andrewtavis/causeinfer) · 个人维护

**Python 因果推断/uplift 建模库：用机器学习估计处理效应**

causeinfer 是一个用于估计平均与条件平均处理效应的 Python 包，内置多种标准 uplift 算法（双模型、交互项、二/四类转换、Reflective/Pessimistic Uplift），配套累积增益与 Qini 曲线等评估工具，并支持迭代模型做效应方差分析。附带 Hillstrom、Mayo PBC、CMF Microfinance 等数据集的下载与格式化功能及示例工程。定位是帮助商业、医学与社会经济领域的学习者实践因果推断。可通过 uv/pip 安装，需 Python >=3.12；GRF、X-Learner 等高级模型仍在计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 6 种标准 uplift 算法（双模型、交互项、类转换等）
- 累积增益/Qini 可视化评估与迭代模型方差分析
- 直接下载并格式化 Hillstrom、Mayo PBC、CMF 等数据集
- 附商业/医学/社会经济三类示例工程

## 适用场景

- 估计营销活动对用户的处理效应并绘制 Qini 曲线
- 分析医学试验中的平均与条件处理效应
- 用随机试验数据对比多种 uplift 模型的效果

## 场景标签

 · 领域:数据科学/因果推断

## 证据(README 行号)

> L14: **causeinfer** is a Python package for estimating average and conditional average treatment effects using machine l
> L57: Separate models for treatment and control groups are trained and combined to derive average treatment effects (Hans

## 星数曲线

```mermaid
xychart-beta
    title "andrewtavis/causeinfer 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 63 --> 66
    line [64, 65, 64, 65, 65]
```

2026-10-27 64 → 2026-11-29 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `94efa436cf22` · [字段定义](../../DATASET.md)*
