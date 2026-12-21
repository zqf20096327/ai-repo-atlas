# rollroyces/deepcatch

⭐ 81 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/rollroyces/deepcatch) · [官网](https://rollroyces.github.io/deepcatch/) · 个人维护

**面向cfDNA多癌早检研究者的开源方法基准与流水线**

DeepCatch 是一个基于公开数据的 cfDNA 多癌早期检测计算框架：将肿瘤突变面板与肿瘤无关的片段组学通道融合，用贝叶斯卡尔曼滤波做纵向追踪，预测组织起源，采用两阶段 CET 流水线。在五个公开血浆队列上评分，每个数字可追溯至提交的 JSON 工件。README 明确声明仅限研究用途，未经临床验证，不具备医疗器械资质；项目当前寻求具备临床血浆队列的湿实验室合作方做外部验证。MIT 许可，Python 3.10+。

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

- 突变面板 + 肿瘤无关片段组学双通道融合（CET 两阶段流水线）
- 跨研究基准与留一研究外推的迁移性测量，附带混淆对照
- 5 通道 DELFI 特征提取器与正则化后期融合/贝叶斯模型平均
- 全部结果数字可由 scripts/ 与提交的 JSON 工件复现

## 适用场景

- 在公开血浆队列上复现跨研究 cfDNA 检测基准
- 为 cfDNA 液体活检方法研究做外部队列验证的分析端
- 评估片段组学特征在队列间的迁移性并设置混淆对照

## 场景标签

 · 领域:生命科学/计算肿瘤学

## 证据(README 行号)

> L19: **DeepCatch** is an open-source computational framework for multi-cancer early detection (MCED) from cell-free DNA 
> L1: > **⚠️ STATUS: research-use-only software benchmark.** NOT clinically validated. NOT a medical device. NOT FDA-appro

## 星数曲线

```mermaid
xychart-beta
    title "rollroyces/deepcatch 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 80 --> 90
    line [89, 88, 83, 81, 81]
```

2026-11-22 89 → 2026-12-21 81（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e61fc7dec89f` · [字段定义](../../DATASET.md)*
