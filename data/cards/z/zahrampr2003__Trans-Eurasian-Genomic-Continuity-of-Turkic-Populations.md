# zahrampr2003/Trans-Eurasian-Genomic-Continuity-of-Turkic-Populations

⭐ 3 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/zahrampr2003/Trans-Eurasian-Genomic-Continuity-of-Turkic-Populations) · 个人维护

**突厥语人群基因组学研究的机器学习分析流水线**

基于 Python 3.12 的计算群体基因组学流水线，整合四个已发表的 PLINK SNP 芯片数据集（共 907 个体、43 个群体），执行基因型协调、MHC/倒位区域掩蔽、FWL 地理与批次正交化、凸优化祖先成分解卷积、f4 对称性检验、ALDER 混合年代估算，以及七阶段嵌套交叉验证分类（ElasticNet/BINN/XGBoost SuperLearner）与 TreeSHAP/Integrated Gradients 可解释性分析。原始数据不随仓库分发，需自行下载放入 data/raw/；通过 run_pipeline.py 一键复现并附 SHA-256 校验清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七阶段流水线覆盖基因型协调、祖先解卷积、混合定年到分类与可解释性
- 完全嵌套 5×5 交叉验证与 43 折留一群体（LOPO）泛化审计
- 58 项产物的 SHA-256 校验清单与 11 项单元测试
- CUDA 可用时自动加速 PyTorch BINN 与 XGBoost，否则 CPU 运行

## 适用场景

- 复现突厥语人群与邻近群体的常染色体祖先成分分析
- 对多面板 SNP 数据做协调化与批次效应正交化处理
- 以嵌套交叉验证流程对群体标签做分类建模与 XAI 分析

## 场景标签

 · 领域:生命科学/群体遗传学

## 证据(README 行号)

> L7: Python 3.12 computational population genomics pipeline for multi-panel PLINK genotype harmonization, symmetric MHC/i
> L29: |**6**|`src/stage6_benchmark.py` & `src/models_binn.py`|Fully nested 5×5 Discovery OOF CV (nesting NNLS poles, IBS 
> L65: Python 3.12 is recommended. CUDA acceleration is used automatically for PyTorch BINN and XGBoost when available; CP

## 星数曲线

```mermaid
xychart-beta
    title "zahrampr2003/Trans-Eurasian-Genomic-Continuity-of-Turkic-Populations 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fd9b45ba6504` · [字段定义](../../DATASET.md)*
