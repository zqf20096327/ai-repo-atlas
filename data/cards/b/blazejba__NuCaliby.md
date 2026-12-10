# blazejba/NuCaliby

⭐ 10 · Python · NOASSERTION · 推送 2026-11-04 · [GitHub](https://github.com/blazejba/NuCaliby) · 个人维护

**蛋白质骨架到核酸序列的设计模型：联合生成编码序列并优化 tRNA/ motif/稳定性**

NuCaliby 是结构条件下的核苷酸序列设计模型：给定蛋白质骨架，直接生成翻译后与目标结构兼容的编码 DNA 序列，也可在氨基酸空间操作。相比事后同义密码子优化，它在完整核苷酸序列空间中搜索，可联合权衡宿主 tRNA 适配、RNA motif 插入与 mRNA 热力学稳定性等目标。仓库提供已发布 checkpoint 及完整的推理、评估、预处理与训练流程，部分流程依赖 ColabFold、TM-align、MMseqs2 等外部可执行文件。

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

- 从 PDB/mmCIF 骨架直接生成编码 DNA 或氨基酸序列
- 可重复的引导目标：tRNA 适配、RNA motif、ViennaRNA 热力学稳定性
- 内置 Protpardelle-1c 权重生成骨架集合用于集成设计
- 提供 183 结构评估集与论文实验的 Make 复现流程

## 适用场景

- 给定蛋白骨架生成适配宿主表达的编码序列
- 在序列设计中插入指定 RNA motif
- 复现论文中的结构恢复与引导实验评估
- 基于本地 RCSB 结构镜像构建训练数据集

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: NuCaliby is a structure-conditioned nucleotide sequence design model. Given a protein backbone, it directly generate
> L9: This repository contains the released checkpoint and the complete inference, evaluation, preprocessing, and training

## 星数曲线

```mermaid
xychart-beta
    title "blazejba/NuCaliby 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5e3dbe4ece6c` · [字段定义](../../DATASET.md)*
