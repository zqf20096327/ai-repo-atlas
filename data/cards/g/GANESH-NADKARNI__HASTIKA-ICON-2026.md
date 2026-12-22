# GANESH-NADKARNI/HASTIKA-ICON-2026

⭐ 7 · Python · 推送 2026-11-15 · [GitHub](https://github.com/GANESH-NADKARNI/HASTIKA-ICON-2026) · 个人维护

**卡纳达语-英语混码仇恨言论检测的竞赛参赛系统复现代码**

ICON-2026 共享任务 A 的提交系统：对卡纳达语-英语混码 YouTube 评论做 Hate/Non-Hate 二分类，将微调后的 MuRIL、XLM-RoBERTa 与校准的 TF-IDF 线性 SVM 的类别概率按网格搜索权重混合。仓库提供数据清洗、分层划分、编码器微调、混合预测与验证的完整脚本及结果表；数据集不随仓库发布，需从主办方获取。README 附带官方测试集 macro-F1 0.7963，并说明混合权重选择可能受验证集污染的限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微调 MuRIL + XLM-RoBERTa 与校准 TF-IDF SVM 的概率混合集成
- 提供复现参赛系统的完整训练/混合/预测脚本与各组件得分权重
- 两个微调模型发布在 Hugging Face Hub，可用 transformers pipeline 加载
- 记录失败实验与验证集污染等限制说明

## 适用场景

- 复现或研究混码文本仇恨言论检测的参赛方案
- 对卡纳达英语混码评论运行分类模型辅助审核
- 参考概率混合集成在共享任务中的实现方式

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3: Binary hate speech detection (Hate / Non-Hate) for Kannada-English code-mixed YouTube comments.
> L4: The system blends the class probabilities of fine-tuned **MuRIL**, **XLM-RoBERTa** and a calibrated

## 星数曲线

```mermaid
xychart-beta
    title "GANESH-NADKARNI/HASTIKA-ICON-2026 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-21 7 → 2026-12-22 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f73b6fefed1a` · [字段定义](../../DATASET.md)*
