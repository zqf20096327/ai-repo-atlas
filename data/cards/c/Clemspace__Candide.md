# Clemspace/Candide

⭐ 15 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Clemspace/Candide) · 组织维护

**面向研究者：1800年前法语历史语言模型及其训练/评测管线**

Candide 提供两个仅用1800年前法语印刷文本训练的语言模型：224M 参数生成模型（base model）与 136M 参数 ModernBERT 架构编码器（用于标注和分类时期文本），以及完整的开放管线（TEI 文件目录到训练评测模型，单 GPU 可运行）和查询工具（文本打分器、浏览器探针）。训练语料封闭不随模型分发。模型在 Hugging Face Spaces 提供公开 demo，也可本地运行；管线支持用于其他语料、语言和时期，并邀请其他团队共享配置与测量结果以便比较。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 224M 生成模型 + 136M ModernBERT 编码器，仅训练于1800年前法语印刷文本
- 从 TEI 文件到训练评测模型的完整开放管线，单 GPU 可运行
- 浏览器探针按词着色显示模型意外度，支持并排比较不同读法
- 决策日志与结果文件完整公开（docs/decisions.md、results/）

## 适用场景

- 评估某段法语文献在1800年前印刷语境下的预期程度
- 对近代早期法语文本做词性标注与分类
- 用自己的历史语料训练时期语言模型
- 在线体验并探查模型对历史拼写的预测行为

## 场景标签

`模型评测` `科研工具` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L17: - **A generative model** (224M parameters), released as a base model.
> L20: - **The pipeline**, from a folder of TEI files to a trained and evaluated model on one GPU:
> L22: - **Tools to question the models**: a scorer for any text and any model, and a browser probe.

## 星数曲线

```mermaid
xychart-beta
    title "Clemspace/Candide 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e53264a5968d` · [字段定义](../../DATASET.md)*
