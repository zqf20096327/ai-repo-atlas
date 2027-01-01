# CornellNLP/ConvoKit

⭐ 661 · Jupyter Notebook · MIT · 推送 2026-12-29 · [GitHub](https://github.com/CornellNLP/ConvoKit) · [官网](https://convokit.cornell.edu/documentation/) · 组织维护

**面向研究者的会话特征提取与社会现象分析工具包**

Cornell 团队维护的 Python 工具包，以兼容 scikit-learn 的统一接口提取会话特征并分析社会现象，涵盖语言协调、礼貌策略、期望会话上下文框架、超图会话表示、语言多样性、会话结果预测（CRAFT）、话轮转向与关键时刻等方法。随包附带 20 余个可下载语料（Wikipedia、Reddit、最高法院、电影对白等）及示例脚本，支持加载自定义语料。需 Python ≥ 3.10，并依赖 spaCy 英文模型与 NLTK punkt。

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

- 统一接口实现语言协调、礼貌策略、超图表示等会话分析方法
- 内置 20 余个开箱即用的会话语料，通过 convokit.download() 获取
- CRAFT 神经模型在线预测会话未来发展结果
- 支持将自定义数据集载入 convokit.Corpus 对象使用

## 适用场景

- 分析 Wikipedia/Reddit 等平台对话中的社会现象
- 对会话进行礼貌策略或语言多样性等特征计算
- 预测在线讨论是否会发展为攻击性行为
- 将自有会话数据导入 Corpus 做研究分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: This toolkit contains tools to extract conversational features and analyze social phenomena in conversations, using
> L44: A neural model for forecasting future outcomes of conversations (e.g., derailment into personal attacks) as they de
> L56: ConvoKit ships with several datasets ready for use "out-of-the-box".

## 星数曲线

```mermaid
xychart-beta
    title "CornellNLP/ConvoKit 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 654 --> 662
    line [655, 656, 657, 658, 659, 661, 661]
```

2026-12-02 655 → 2027-01-01 661（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `169923d77460` · [字段定义](../../DATASET.md)*
