# niklases/PyPEF

⭐ 17 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/niklases/PyPEF) · 个人维护

**基于序列的蛋白质工程适配度预测命令行框架**

PyPEF 是 Python 3 编写的蛋白质工程框架，从蛋白序列（及结构，取决于所用 PLM 嵌入）预测适配度。支持 one-hot、AAindex 描述符、DCA 共进化编码以及 ESM/ProSST/ProteinMPNN 等 PLM 嵌入；混合模型通过少样本微调与差分进化优化的加权集成结合无监督与微调模型输出。提供 pip 安装的 CLI 与简易 GUI，亦可经 Docker 运行；输入为野生型 FASTA 与变异-适配度 CSV。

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

- 多种序列编码：one-hot、AAindex 描述符、DCA 共进化、PLM 嵌入（ESM/ProSST/ProteinMPNN）
- 混合模型：无监督与微调模型输出的加权集成，权重用差分进化按 Spearman 相关优化
- 组合预测集系统生成（双/三/四重替换重组）与 Metropolis-Hastings 体硅定向进化
- 提供 CLI、可选 GUI 与 Docker 镜像两种运行方式

## 适用场景

- 用少量实验测得的变异-适配度数据训练模型并预测未测变异的适配度
- 对小数据量（low N）或深突变外推任务做回归建模
- 系统生成组合变异集合并批量预测以筛选候选突变
- 从 MSA 推断 DCA 参数获取耦合信息与高进化氨基酸位点

## 场景标签

 · 领域:生命科学/蛋白质工程

## 证据(README 行号)

> L9: a framework written in Python 3 for performing sequence-based machine learning-assisted protein engineering to predi
> L18: When incorporating DCA and PLM features, both models are fine-tuned via few-shot learning on a subset of the traini
> L162: Training and testing a model (encoding technique = {`aaidx`, `onehot`, `dca`}, regression model = {`pls`, `ridge`,

## 星数曲线

```mermaid
xychart-beta
    title "niklases/PyPEF 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7d5de39307f5` · [字段定义](../../DATASET.md)*
