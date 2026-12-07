# rollroyces/deepcatch

⭐ 88 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/rollroyces/deepcatch) · [官网](https://rollroyces.github.io/deepcatch/) · 个人维护

**研究者用开放数据 cfDNA 多癌早期检测方法基准**

开源计算框架与基准，基于公共血浆队列（FinaleDB、TCGA、GEO）做多癌早期检测（MCED）方法研究：组合肿瘤知情突变 panel（CADD/AlphaMissense 加权）与肿瘤无关片段组学通道（DELFI、核小体定位、末端基序等约 70 维特征），含跨研究协调、两种混杂对照、留一研究外推验证、正则化后期融合与贝叶斯模型平均，并提供 FastAPI /predict 接口与快速上手 notebook。仅限研究用途，非临床验证，不作为医疗器械；作者在寻求湿实验合作方提供带标签队列做外部队列验证。MIT 许可，结果数字可追溯至提交的 JSON 工件。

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

- 跨研究基准：5 种子×5 折 OOF 与逐研究 z-score 协调及两种混杂对照
- 在从未训练的公共出版物上做外部验证（pub 7 AUC 0.9444，pub 1 AUC 0.708）
- 5 通道 DELFI 片段组学特征提取与突变通道后期融合
- 提供 FastAPI /predict、Jupyter 快速上手 notebook 与可复现脚本

## 适用场景

- 在公共 cfDNA 队列上复现或对比 MCED 检测方法
- 评估模型跨研究/跨检测平台迁移性能
- 为癌症早筛研究做片段组学特征提取与融合实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L18: **DeepCatch** is an open-source computational framework for multi-cancer early detection (MCED) from cell-free DNA 
> L88: - **Cross-study cancer detection** — pooled 5-seed × 5-fold OOF on open-data cfDNA (FinaleDB pubs 6 + 8, n=627 samp

## 星数曲线

```mermaid
xychart-beta
    title "rollroyces/deepcatch 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-21", "2026-11-27", "2026-12-07"]
    y-axis "stars" 87 --> 90
    line [88, 89, 88, 88]
```

2026-11-07 88 → 2026-12-07 88（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ec180ab8b7b8` · [字段定义](../../DATASET.md)*
