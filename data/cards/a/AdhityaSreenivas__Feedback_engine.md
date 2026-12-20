# AdhityaSreenivas/Feedback_engine

⭐ 3 · Python · 推送 2026-12-19 · [GitHub](https://github.com/AdhityaSreenivas/Feedback_engine) · [官网](https://feedbackengine.perfectionists.me) · 组织维护

**零售门店多语言反馈的分类、异常检测与路由简报系统**

面向零售连锁的 Voice-of-Store 处理管线：将应用评价、在线评论、客服工单与员工交接记录分类为问题类型（33 类）、严重度与可行动性；按周用客流归一化的 Gamma-Poisson/NegBin/CUSUM 方法检测单一门店的新兴问题（FDR ≤ 0.05），按五团队归属路由，并生成各区域单页 PDF 周报与 Streamlit 仪表盘。模型运行时仅依赖 pandas/numpy/scipy/scikit-learn，模型在运行时从标注 CSV 训练，无预训练权重。作为 RT-05 竞赛提交构建，需主办方提供的数据文件才能运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多语言（EN/Hinglish/HI/MR/TA）反馈分类：问题类型、严重度、可行动性三头输出
- 客流归一化的周度因果新兴问题检测，含证据门控与每周至多 3 条上限
- 五区域单页 PDF 周报与 8 页 Streamlit 仪表盘，P1 安全队列
- 131 项测试（90% 分支覆盖），检测器约 21.8 秒处理 4 万条记录

## 适用场景

- 把门店反馈自动分类并分派给对应职能团队
- 提前发现单一门店急剧上升的运营问题
- 为区域管理者生成每周问题简报

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L48: 1. **Classify** every record: issue type (33 classes from the organiser taxonomy), severity
> L69: |Classifier|TF-IDF features; issue ensemble (LR + calibrated SVM + Complement NB); severity model + taxonomy floors

## 星数曲线

```mermaid
xychart-beta
    title "AdhityaSreenivas/Feedback_engine 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7b0181f3f97b` · [字段定义](../../DATASET.md)*
