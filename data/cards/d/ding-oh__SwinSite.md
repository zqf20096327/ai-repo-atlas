# ding-oh/SwinSite

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ding-oh/SwinSite) · [官网](https://doi.org/10.1021/acs.jcim.5c02734) · 个人维护

**从3D蛋白结构预测配体结合位点的研究工具**

SwinSite 读取蛋白质三维结构（PDB 等 Open Babel 支持格式），将原子特征体素化为网格，经 U 形编码器-解码器（3D 卷积 + Swin Transformer 模块）输出逐体素结合概率，分割并排序口袋候选。仓库提供推理代码、4 个交叉验证检查点（集成使用）、3 个示例蛋白和 py3Dmol 可视化 notebook；训练代码与数据未包含。通过 conda + pip 安装，可用 GPU 或 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3D Swin Transformer 与 CNN 混合架构，输出逐体素结合概率并分割为排序口袋
- 4 个交叉验证检查点集成推理，克隆即含模型权重可直接运行
- 支持 Open Babel 可读的多种输入格式与超大蛋白的分块网格预测
- notebook 用 py3Dmol 可视化预测口袋与晶体配体

## 适用场景

- 对已知 PDB 结构预测小分子配体的结合口袋
- 药物发现流程中筛选结合位点候选
- 将预测口袋导出为 mol2 供下游分析
- 通过 notebook 交互式查看预测结果与晶体配体的对比

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: SwinSite predicts ligand binding sites from the 3D structure of a protein. It voxelizes the protein into a grid of
> L65: follows the order of segmentation. The run uses a GPU when one is available (`--cpu` forces the CPU), and

## 星数曲线

```mermaid
xychart-beta
    title "ding-oh/SwinSite 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-31 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7f5c8d916a35` · [字段定义](../../DATASET.md)*
