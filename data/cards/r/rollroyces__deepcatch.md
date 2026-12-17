# rollroyces/deepcatch

⭐ 83 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/rollroyces/deepcatch) · [官网](https://rollroyces.github.io/deepcatch/) · 个人维护

**cfDNA 多癌早检开源方法基准：公开血浆队列上可复现评分**

面向 cfDNA 多癌早期检测（MCED）研究的开源计算框架与基准：将肿瘤知情突变 panel 与肿瘤不可知片段组学通道融合为约 70 维特征，配合贝叶斯 Kalman 纵向追踪与两阶段 CET 流程，输出癌症检测分数与组织起源预测。所有实验基于公开数据（FinaleDB、TCGA、GEO），每个数字对应已提交的 JSON 工件，可端到端审计；带 FastAPI /predict 接口与 Jupyter 快速上手 notebook。项目声明仅供方法研究、未经临床验证、非医疗器械，并公开征集湿实验室队列合作。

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

- 5 通道 DELFI 片段组学特征提取 + TCGA 突变 panel（CADD/AlphaMissense 加权）融合
- 跨研究基准含真混杂对照与留一研究外推两种验证协议
- FastAPI Swagger UI 提供 POST /predict 推理接口
- 公开征集带肿瘤负荷轴的临床血浆队列做外部验证

## 适用场景

- 在公开 cfDNA 队列上复现或扩展 MCED 检测基准
- 评估新片段组学/甲基化特征在跨研究设定下的迁移性
- 为 cfDNA 方法学论文生成带混杂对照的基准数字
- 作为湿实验室合作的现成分析管线基线

## 场景标签

 · 领域:生物医学/癌症检测方法研究

## 证据(README 行号)

> L18: **DeepCatch** is an open-source computational framework for multi-cancer early detection (MCED) from cell-free DNA 
> L88: - **Cross-study cancer detection** — pooled 5-seed × 5-fold OOF on open-data cfDNA (FinaleDB pubs 6 + 8, n=627 samp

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `d676fc8424ee` · [字段定义](../../DATASET.md)*
