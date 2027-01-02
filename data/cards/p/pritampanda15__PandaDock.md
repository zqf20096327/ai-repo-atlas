# pritampanda15/PandaDock

⭐ 108 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/pritampanda15/PandaDock) · [官网](https://www.biorxiv.org/content/10.64898/2026.08.19.745667v1) · 个人维护

**面向药物研究者的分子对接工具套件，带 GNN 亲和力打分**

PandaDock 是一个分子对接套件，将柔性配体构象搜索（逐键采样、SO(3) 姿态采样、L-BFGS 解析梯度弛豫）与 SE(3)-等变图神经网络打分函数结合，GNN 在 741,706 个共折叠复合物上训练。提供 10 个 CLI 入口共 48 个子命令，覆盖虚拟筛选、共价对接、MM-GBSA 重打分、SAR 系列报告、PoseBusters 校验及 Dock-to-MD 导出，附带 PandaDock Studio Web GUI。面向结构生物学与药物化学研究者；GNN 扩展（PyTorch/PyG）为可选安装，GPU 搜索标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SE(3)-等变 GNN 亲和力打分，支持训练与预测（pandadock gnn 系列 8 个子命令）
- 柔性配体搜索：全旋转键采样、预计算亲和力网格、秒到分钟级搜索
- 48 个 CLI 命令覆盖虚拟筛选、共价对接、金属蛋白、MM-GBSA 重打分与 SAR 报告
- 内置 PoseBusters 化学几何校验与 300-DPI 报告（PDF/HTML/PandaMap 2D 图）

## 适用场景

- 对蛋白-配体复合物做柔性分子对接并输出结合姿态
- 用预训练 GNN 预测复合物结合亲和力
- 批量虚拟筛选配体库并生成 PDF/HTML 报告
- 把对接结果一键导出为 OpenMM/GROMACS 分子动力学起点

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L46: **PandaDock** is a molecular docking suite combining a flexible-ligand
> L73: - **PandaDock-GNN** — SE(3)-equivariant affinity scoring, R = 0.53 on PDBbind
> L120: |`pandadock gnn predict`|Predict binding affinity (and v5 pose RMSD) for a complex|

## 星数曲线

```mermaid
xychart-beta
    title "pritampanda15/PandaDock 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 105 --> 109
    line [107, 106, 107, 108, 108]
```

2026-12-03 107 → 2027-01-02 108（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `46d8057148a6` · [字段定义](../../DATASET.md)*
