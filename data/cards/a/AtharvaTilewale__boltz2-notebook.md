# AtharvaTilewale/boltz2-notebook

⭐ 20 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/AtharvaTilewale/boltz2-notebook) · [官网](https://atharvatilewale.github.io/boltz2-notebook/) · 组织维护

**基于 Boltz-2 的 Colab 笔记本：蛋白质结构预测与结合亲和力分析**

将 Boltz-2 深度学习模型封装为 Google Colab 引导式表单流水线：输入蛋白质、DNA/RNA 与小分子配体（SMILES/CCD），输出带置信度评分的三维结构、结合亲和力估计（结合概率与预测 IC50）及自包含 HTML 报告，无需安装、命令行或 YAML。提供 Advanced/Standard/Batch/Ligand screen 四种笔记本，支持 CSV/FASTA 批量筛选与排序；同一代码可在自有 Linux 机器上运行。模型权重约 6 GB，蛋白质序列默认发送至 ColabFold MSA 服务器。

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

- 表单式输入校验（序列/SMILES/CCD）并生成 YAML，零命令行操作
- 输出 per-residue pLDDT、PAE、ipTM 及结合概率、预测 IC50 与 ΔG
- 四类笔记本覆盖单体、复合物、批量筛选与配体排序（含已知结合剂对照）
- 每个任务生成自包含 HTML 报告与可复现运行记录（引擎/PyTorch/CUDA/GPU 版本）

## 适用场景

- 在浏览器中预测蛋白质及其与配体的复合物结构
- 用 CSV/FASTA 批量筛选小分子并按预测亲和力排序
- 在自有 Linux GPU 机器上离线运行同样的预测流水线

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: **Boltz2-Notebook** puts Boltz-2 behind a guided form in Google Colab. Describe your molecules (proteins, DNA, RNA
> L14: and small-molecule ligands), press run, and get a predicted 3-D structure with confidence scores, a binding-affinit
> L57: - **Binding affinity** for small-molecule ligands: the probability that the ligand binds, and the predicted IC50 in

## 星数曲线

```mermaid
xychart-beta
    title "AtharvaTilewale/boltz2-notebook 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-24 19 → 2026-12-23 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9848b207f409` · [字段定义](../../DATASET.md)*
