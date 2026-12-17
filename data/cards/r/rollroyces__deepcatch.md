# rollroyces/deepcatch

⭐ 83 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/rollroyces/deepcatch) · [官网](https://rollroyces.github.io/deepcatch/) · 个人维护

**基于 cfDNA 的多癌早检开源方法基准：供科研人员复现与验证**

面向多癌早期检测（MCED）研究的开源计算框架与开放数据基准：将肿瘤变异 panel 与肿瘤无关的片段组学通道结合，用贝叶斯 Kalman 滤波做纵向追踪并预测组织起源，采用两阶段 CET 流水线。所有数字运行于公开数据（FinaleDB/TCGA/GEO），每个结果可溯源到已提交的 JSON 工件；声明仅限研究用途，未经临床验证，不具备医疗器械地位，目前缺少配对纵向标本与前瞻验证数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 变异 panel + 肿瘤无关片段组学双通道的两阶段 CET 流水线
- 跨研究基准与留一研究法迁移测量，附带混杂对照
- 5 通道 DELFI 特征提取器与正则化后期融合/贝叶斯模型平均
- FastAPI 服务提供 POST /predict，含浏览器实录演示与 notebook 快速上手

## 适用场景

- 在公开血浆队列上复现多癌早检基准结果
- 为 cfDNA 方法研究做跨研究迁移与混杂因素评估
- 寻找外部临床队列做验证合作的课题组入手现成分析基线

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L18: **DeepCatch** is an open-source computational framework for multi-cancer early detection (MCED) from cell-free DNA 
> L1: > **⚠️ STATUS: research-use-only software benchmark.** NOT clinically validated. NOT a medical device. NOT FDA-appro
> L2: > Headline: open-data cross-study AUC **0.9770 ± 0.0013** on FinaleDB publications 6+8 (n=627), on the per-sample-no

## 星数曲线

```mermaid
xychart-beta
    title "rollroyces/deepcatch 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-27", "2026-12-16", "2026-12-17"]
    y-axis "stars" 82 --> 90
    line [88, 89, 88, 83, 83]
```

2026-11-18 88 → 2026-12-17 83（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5cb7ada703df` · [字段定义](../../DATASET.md)*
