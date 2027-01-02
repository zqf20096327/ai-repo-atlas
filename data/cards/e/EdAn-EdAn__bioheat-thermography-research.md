# EdAn-EdAn/bioheat-thermography-research

⭐ 47 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/EdAn-EdAn/bioheat-thermography-research) · 个人维护

**物理信息混合模型的乳腺癌热成像分诊研究展示仓库**

展示型研究仓库：将多视角后期融合 CNN 与 2D 轴对称 Pennes 生物热传导逆求解器耦合，用于可解释、非侵入式的乳腺红外热成像临床分诊。基于 Mendeley Data 语料（N=119）做受试者级划分以消除多视角泄漏；CNN 提取三视角嵌入并与 6 个物理描述子融合；逆求解器恢复肿瘤深度、半径、代谢热生成与血液灌注参数并提供 95% 置信区间。核心数值 FDM 内核、训练权重与患者数据被有意保留，仅发布接口规范、基准摘要与演示材料。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多视角后期融合 CNN 与 Pennes 生物热逆求解器的混合架构
- 受试者级划分（N=119）消除多视角数据泄漏
- 2D 轴对称 FDM 逆求解器运行时 < 1.5 s，输出 95% 置信区间
- 核心内核、权重与数据保留，仅发布净化接口与基准元数据

## 适用场景

- 研究乳腺红外热成像的物理信息机器学习方法
- 查阅基准摘要与评估协议的可复现接口
- 了解多视角图像融合与物理描述子的融合设计

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: **Coupling Multi-View Late Fusion CNNs and 2D Axisymmetric Pennes Bioheat Inverse Solvers for interpretable, non-inv
> L25: 1. **Strict Subject-Wise Partitioning (`N = 119`)** on the Mendeley Data breast thermography corpus, eliminating mu

## 星数曲线

```mermaid
xychart-beta
    title "EdAn-EdAn/bioheat-thermography-research 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30 --> 48
    line [31, 40, 47, 47]
```

2026-12-30 31 → 2027-01-02 47（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1da1c6725c6c` · [字段定义](../../DATASET.md)*
