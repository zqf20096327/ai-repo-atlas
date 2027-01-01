# SamratDuttaOfficial/WaterSheep

⭐ 14 · Python · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/SamratDuttaOfficial/WaterSheep) · [官网](https://samratduttaofficial.github.io/WaterSheep/) · 个人维护

**校准决策模型：为文本的是非/选择/评分/多标签问题给出带概率的答案**

WaterSheep 是基于 ModernBERT 微调、加校准头的决策模型，对任意文本回答 yes/no、单选、评分和多标签四类问题，每个选项输出概率；支持按问题类型做温度校准（README 附 ECE 与基准表）。提供 Python 包、CLI、本地 HTTP 服务、浏览器端 JS 与 ONNX Runtime 用法，并自称是 Jev 的开源替代，兼容其 /v1/systemone 接口与 TypeSafe Python SDK。限制：仅英文、长输入截断、评分类准确率较低、不建议单独用于高风险决策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类问题（noul/choice/score/multi）均输出逐选项概率
- 提供 transformers pipeline、Python 包、CLI、本地 HTTP 服务与浏览器 JS 多种用法
- 提供 LangChain Runnable 与 LlamaIndex 节点后处理器集成
- 支持从本地 NDJSON 决策记录热启动微调

## 适用场景

- 客服工单按问题自动路由到 billing/shipping/support 等团队
- RAG 检索后过滤与查询无关的段落
- 对文本批量做多标签分类并利用置信度阈值控制覆盖

## 场景标签

 · 领域:机器学习/文本决策模型

## 证据(README 行号)

> L17: WaterSheep answers yes/no, single-choice, rating and multi-label questions about any text, with a
> L40: Every answer includes a probability for each option.

## 星数曲线

```mermaid
xychart-beta
    title "SamratDuttaOfficial/WaterSheep 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a0c0458e1063` · [字段定义](../../DATASET.md)*
