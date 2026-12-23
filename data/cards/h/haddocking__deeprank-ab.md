# haddocking/deeprank-ab

⭐ 31 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/haddocking/deeprank-ab) · 组织维护

**给抗体-抗原对接模型打分排序的几何深度学习工具**

DeepRank-Ab 是一个几何深度学习打分函数，读取原始 PDB 文件，依次执行链检测、特征生成（ESM-2 嵌入、CDR 注释、原子级图）与 EGNN 推理，输出预测 DockQ 分数及结构质量标记（重轻链接触、VDW 冲突标志）。面向结构生物学研究者，用于抗体-抗原对接模型的排序与质量预测。提供 CLI 与 Python API，仅支持 Linux（macOS 走 Docker），首次运行需下载约 2.5GB 的 ESM-2 权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输入 PDB 自动完成链检测、ESM-2 嵌入、CDR 注释与原子级图构建
- EGNN 推理输出预测 DockQ 分数与 HL 接触/VDW 冲突质量标记
- 支持单模型或 ensemble 输入，同一序列只嵌入一次以加速批量打分
- 提供 GHCR 发布的 CPU/GPU 双镜像与 Python API（可嵌入 haddock3 模块）

## 适用场景

- 对接产出的多个抗体-抗原模型按预测 DockQ 排序
- 检查对接模型的轻重链接触与空间冲突风险
- 在 HADDOCK3 流程中通过 Python API 批量打分模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: DeepRank-Ab is a geometric deep learning scoring function for ranking antibody-antigen docking
> L7: (ESM-2 embeddings, CDR annotation, atom-level graphs), and EGNN inference to produce a predicted
> L25: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "haddocking/deeprank-ab 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-10", "2026-12-23"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-24 30 → 2026-12-23 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7de94965d2d8` · [字段定义](../../DATASET.md)*
