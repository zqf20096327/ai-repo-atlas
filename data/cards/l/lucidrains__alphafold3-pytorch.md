# lucidrains/alphafold3-pytorch

⭐ 1,701 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lucidrains/alphafold3-pytorch) · 个人维护

**科研人员：用 PyTorch 实现 AlphaFold 3 做生物分子结构预测**

Google DeepMind AlphaFold 3 论文的 PyTorch 独立实现，支持蛋白质等生物分子复合物的结构预测与训练。提供 pip 安装、PDB 数据集下载/过滤/聚类的完整脚本流程、分子级输入处理、置信度计算与样本排序，并附带含 GPU 依赖的 Docker 镜像用于训练与推理。面向研究人员社区（Discord 讨论），另有第三方维护的 Lightning+Hydra 分支与 Triton 优化版本 MegaFold。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 pip 安装的 AlphaFold 3 PyTorch 实现库
- 包含 PDB 数据集下载、过滤、聚类的数据准备脚本
- 提供含 CUDA/PyTorch 依赖的 Docker 镜像
- 支持分子级输入处理、置信度度量与样本排序

## 适用场景

- 训练自己的 AlphaFold 3 模型做结构预测
- 复现并研究 AlphaFold 3 论文算法
- 准备与聚类 PDB mmCIF 训练数据

## 场景标签

`科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L5: Implementation of Alphafold 3 in Pytorch
> L74: $ pip install alphafold3-pytorch
> L99: To acquire the AlphaFold 3 PDB dataset, first download all first-assembly (and asymmetric unit) complexes in the Pr

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/alphafold3-pytorch 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1697 --> 1703
    line [1698, 1699, 1700, 1699, 1701, 1702, 1701, 1701]
```

2026-12-04 1,698 → 2027-01-02 1,701（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d687332e167b` · [字段定义](../../DATASET.md)*
