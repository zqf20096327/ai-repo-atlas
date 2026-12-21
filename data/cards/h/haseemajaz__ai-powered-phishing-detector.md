# haseemajaz/ai-powered-phishing-detector

⭐ 4 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/haseemajaz/ai-powered-phishing-detector) · [官网](https://haseemajaz.com) · 个人维护

**教学用钓鱼短信分类器：TF-IDF+LR 输出标签与置信度解释**

安全作品集系列第 13 个教育性入门项目：用 TF-IDF + Logistic Regression 对短消息做二分类，命令行预测时输出标签、钓鱼概率、与 0.50 阈值的距离（置信度）及推动判断的前 5 个词的贡献分。仅在仓库内自造的 24 条合成消息上训练（12/12），不含真实钓鱼邮件与真实邮箱，README 明确警告勿指向真实邮箱。附 4 个单元测试与 docs/ 架构说明，依赖 scikit-learn 与 Python，通过 venv 源码方式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TF-IDF + Logistic Regression 短消息钓鱼分类（概率+置信度+top5 词贡献解释）
- 仅用 24 条合成演示消息训练，无真实钓鱼数据
- 4 个单元测试与 docs/architecture.md 架构说明
- 命令行单条消息预测，输出 0.00-1.00 概率

## 适用场景

- 学习文本分类检测模型的构建与置信度解释方式
- 作为安全方向作品集的可运行示例项目
- 理解小型演示模型的局限（概率接近阈值时的不确定）

## 场景标签

`网络安全` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Classify a short message as `phishing-like` or `legitimate`, and explain
> L17: - Trains a TF-IDF + Logistic Regression classifier on the synthetic
> L18:  messages in `src/data.py` (12 phishing-like, 12 legitimate).

## 星数曲线

```mermaid
xychart-beta
    title "haseemajaz/ai-powered-phishing-detector 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-20 4 → 2026-12-21 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `95d5d8339677` · [字段定义](../../DATASET.md)*
