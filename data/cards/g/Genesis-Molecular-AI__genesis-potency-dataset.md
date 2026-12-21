# Genesis-Molecular-AI/genesis-potency-dataset

⭐ 22 · CC-BY-SA-4.0 · 推送 2026-11-30 · [GitHub](https://github.com/Genesis-Molecular-AI/genesis-potency-dataset) · 组织维护

**541 万条蛋白-配体活性公开数据集，用于训练与评估效力预测模型**

GenesisPotency-2026 汇集 ChEMBL 37、BindingDB、PubChem HTS 的公共蛋白-配体测量数据：1,773,271 条效力值（IC50/Ki/Kd）与 3,637,345 条二分类标签，含 200,662 条性质匹配的合成诱饵化合物，每行保留上游记录溯源（ChEMBL activity ID、PubChem AID/CID/SID 等）。其中 1,451 行经 LLM agent 核对源文献后修正并标记。数据以 Parquet/Hugging Face datasets 格式发布，附带论文的 ranking 与 hitid 公共评估集。完整文件加载需约 11 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-SA-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5,410,616 行数据，每行链接上游记录，支持溯源核对
- 1,451 行经 LLM agent 核对源文档后修正并以 corrected_by_agent 标记
- 附带论文公共评估集（ranking/hitid split）与训练数据分离
- 提供 polars 加载与 datasets 流式读取示例

## 适用场景

- 训练和评估蛋白-配体效力预测模型
- 药物发现中的命中化合物识别基准测试
- 需要上游数据溯源的化学信息学研究

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: **5.4 million public protein–ligand potency and activity measurements, with full upstream provenance.**
> L12: GenesisPotency-2026 is the public-source part of the protein–ligand potency data that Genesis
> L23: - 1,451 rows were **corrected by an LLM agent** that checked source documents, and are flagged.

## 星数曲线

```mermaid
xychart-beta
    title "Genesis-Molecular-AI/genesis-potency-dataset 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-21"]
    y-axis "stars" 10 --> 23
    line [11, 13, 19, 21, 22, 22]
```

2026-11-22 11 → 2026-12-21 22（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `13df770b149b` · [字段定义](../../DATASET.md)*
