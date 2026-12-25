# Protein-Engineering-Framework/PyPEF

⭐ 26 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Protein-Engineering-Framework/PyPEF) · 组织维护

**蛋白质工程研究者：从序列预测蛋白适应度**

Python 3 编写的序列级机器学习辅助蛋白质工程命令行框架，从氨基酸序列（及结构信息）预测蛋白质适应度。支持 one-hot、AAindex 描述符、DCA 共进化编码与 ESM/ProSST/ProteinMPNN 语言模型嵌入；hybrid 模式通过少样本微调与差分进化优化加权集成。输入为野生型 FASTA 与变异-适应度 CSV，提供模型训练、测试、预测集生成、in silico 定向进化（Metropolis-Hastings）、低 N 工程模拟等子命令，附带 GUI 与 Docker 镜像。开发主仓库在 niklases/PyPEF，本仓库为其镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种序列编码：one-hot、AAindex、DCA、ESM/ProSST/ProteinMPNN 嵌入
- hybrid 模式：无监督与微调模型的加权集成，权重由差分进化优化
- in silico 定向进化（Metropolis-Hastings）与重组预测集系统生成
- 提供 PyPI 安装、Docker 镜像与可选 GUI

## 适用场景

- 基于已有变异-适应度数据训练模型并预测未测变异的适应度
- 系统生成并预测双/三/四重替换的重组变体
- 低突变数据量下的蛋白质工程模拟任务
- 用 in silico 定向进化探索候选突变序列

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: a framework written in Python 3 for performing sequence-based machine learning-assisted protein engineering to pred
> L25: When incorporating DCA and PLM features, both models are fine-tuned via few-shot learning on a subset of the traini

## 星数曲线

```mermaid
xychart-beta
    title "Protein-Engineering-Framework/PyPEF 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-26 26 → 2026-12-25 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `322c025b9da1` · [字段定义](../../DATASET.md)*
