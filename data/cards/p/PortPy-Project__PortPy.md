# PortPy-Project/PortPy

⭐ 211 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/PortPy-Project/PortPy) · 组织维护

**癌症放疗计划研究的开源 Python 平台与 AI 基准**

PortPy 面向医学物理、数学优化与 AI/ML 研究者，提供放疗（IMRT/VMAT）计划建模、优化与评估的统一工具链：内置 329 例患者的临床级剂量矩阵与专家参考计划、CVXPY 形式的临床部署优化器与混合整数全局最优参照、Eclipse/DICOM-RT 导入导出，以及 PortPy.AI 三任务基准（beamlet 剂量预测、总剂量预测、计划优化，含冻结数据划分与基线模型）。数据托管在 Hugging Face，按患者约 2–20 GB 下载；剂量预测模块需 GPU。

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

- 329 例患者数据（200 肺、129 前列腺），含临床委托 TPS 计算的剂量影响矩阵
- PortPy.AI 三任务基准：冻结数据划分、基线模型与最终可交付计划评分协议
- CVXPY 求解器无关：SCS/Clarabel 内置，可一行切换 MOSEK/Gurobi
- 与 Varian Eclipse 双向集成，导出 DICOM-RT 可交付计划

## 适用场景

- 在真实患者数据上复现或开发 IMRT/VMAT 优化算法
- 训练和评测放疗剂量预测的深度学习模型
- 将研究计划导出为 DICOM-RT 在临床 TPS 中重算对比
- 用混合整数模型生成全局最优参照来检验启发式算法

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L20: **PortPy** is an open-source Python platform for **cancer radiotherapy treatment-planning research**.
> L67: - **An end-to-end AI benchmark.** PortPy.AI defines three tasks (beamlet-dose
> L136: physics-based dose calculation; PortPy.AI provides three baseline models for it (3D U-Net, 3D ViT,

## 星数曲线

```mermaid
xychart-beta
    title "PortPy-Project/PortPy 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-28", "2026-12-31"]
    y-axis "stars" 196 --> 212
    line [197, 198, 200, 203, 204, 205, 206, 208, 209, 210, 211]
```

2026-12-02 197 → 2026-12-31 211（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `286aa6326c34` · [字段定义](../../DATASET.md)*
