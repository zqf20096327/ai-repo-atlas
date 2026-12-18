# rollroyces/deepcatch

⭐ 83 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/rollroyces/deepcatch) · [官网](https://rollroyces.github.io/deepcatch/) · 个人维护

**面向科研者的 cfDNA 多癌早检开放数据基准与流程库**

DeepCatch 是一个开源计算框架，基于无细胞 DNA（cfDNA）做多癌早期检测（MCED）：组合肿瘤知情突变 panel 与肿瘤无关片段组学通道，用贝叶斯 Kalman 滤波做纵向追踪，预测组织起源，采用两阶段 CET（Capture→Enhance→Triage）流程。所有数字运行于公开数据（FinaleDB、TCGA、GEO）并可追溯到提交的 JSON 工件；跨研究基准带每研究协调化与两种混杂控制，提供留一研究外推测量。项目明确声明仅供方法研究、未经临床验证、非医疗器械，并公开征集带临床血浆队列的湿实验室合作者。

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

- 突变 panel LLR 与肿瘤无关片段组学通道的两阶段 CET 流程
- 跨研究基准含每研究协调化与两种混杂控制（GC 校正/逐样本归一化对比）
- 留一研究外推测量与公开外部队列评分协议
- 所有结果数字可追溯到提交的 JSON 工件

## 适用场景

- 在公开 cfDNA 队列上复现多癌早检基准结果
- 为自有癌症/对照血浆队列跑同一外部验证协议
- 评估不同归一化通道的跨研究迁移表现

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L18: **DeepCatch** is an open-source computational framework for multi-cancer early detection (MCED) from cell-free DNA 
> L42: **This project has the analysis pipeline; it does not have the clinical plasma.** Everything published here runs on

## 星数曲线

```mermaid
xychart-beta
    title "rollroyces/deepcatch 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-27", "2026-12-16", "2026-12-18"]
    y-axis "stars" 82 --> 90
    line [88, 89, 88, 83, 83]
```

2026-11-19 88 → 2026-12-18 83（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3e1db6ac50d2` · [字段定义](../../DATASET.md)*
