# rollroyces/deepcatch

⭐ 88 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/rollroyces/deepcatch) · [官网](https://rollroyces.github.io/deepcatch/) · 个人维护

**面向 cfDNA 早期癌症检测研究者的开放数据多模态基准方法框架**

开源计算框架，用于基于游离 DNA（cfDNA）的多癌早期检测（MCED）方法研究。融合肿瘤知情突变面板与肿瘤无关片段组学通道，特征涵盖 DELFI、核小体定位、4-mer 末端基序等约 70 维向量，采用两阶段 CET（Capture → Enhance → Triage）流程并含贝叶斯 Kalman 纵向追踪（仅合成数据验证）。全部运行于公开数据（FinaleDB、TCGA、GEO），每个数字可溯源到提交的 JSON 工件。README 明确声明仅为方法研究用途，未经临床验证，并公开征集湿实验室合作者提供带标签血浆队列。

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

- 5 通道 DELFI 特征提取与约 70 维多模态特征向量融合
- 跨研究基准与真混杂对照、留一研究迁移测量
- 突变面板 LLR 带 CADD/AlphaMissense 加权（TCGA-LUAD，AUC 0.921 @ 0.1% ctDNA）
- 所有结果数字可溯源至提交的 JSON 工件

## 适用场景

- 在公开 cfDNA 数据上复现和审计 MCED 检测基准
- 开展片段组学/甲基化特征提取的癌症检测方法研究
- 为新测序队列接入统一的外部验证与混杂对照协议

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L18: **DeepCatch** is an open-source computational framework for multi-cancer early detection (MCED) from cell-free DNA 
> L87: - **Multi-modal fragmentomics** — DELFI (5Mb / 100kb bin ratios), MFS, nucleosome positioning, FSD histograms, THEM

## 星数曲线

```mermaid
xychart-beta
    title "rollroyces/deepcatch 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-21", "2026-11-27", "2026-12-03"]
    y-axis "stars" 87 --> 90
    line [88, 89, 88, 88]
```

2026-10-31 88 → 2026-12-03 88（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7623300069af` · [字段定义](../../DATASET.md)*
