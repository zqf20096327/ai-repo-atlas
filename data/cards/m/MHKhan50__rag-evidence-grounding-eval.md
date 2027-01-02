# MHKhan50/rag-evidence-grounding-eval

⭐ 10 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/MHKhan50/rag-evidence-grounding-eval) · 个人维护

**评测本地小模型 RAG 回答的引用是否真正支持答案**

在 HotpotQA distractor 设置上对本地运行的小模型做两轮问答（纯作答与带引用作答），测量精确匹配、引用的查准/查全/F1，以及一个纯代码校验（引用 id 必须存在且答案须出现在被引句中）的通过率与准确率差。附带消融实验，分离 JSON 输出、引用任务与提示顺序三个因素，定位 qwen2.5:3b 准确率下降的原因。数据首次运行时下载，输出 JSONL 与 summary 文件。面向研究本地模型 RAG 可靠性的开发者/研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 测量引用质量：对 gold 支撑句计算 precision/recall/F1
- 纯代码校验（无 LLM 调用）输出 coverage 与通过/未通过准确率差
- 消融实验分离 JSON、引用任务与提示顺序的影响
- 固定 200 题样本（seed 2026），paired bootstrap 置信区间

## 适用场景

- 复现或扩展本地小模型的引用可靠性评测
- 比较不同提示顺序对模型作答与引用的影响
- 验证低成本代码校验能否用于决定何时转人工复核

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L25: Measured:
> L31: - **The code check:** every cited id must exist, and a non yes/no answer must appear in a cited sentence. The resul

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/rag-evidence-grounding-eval 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `92636d1374df` · [字段定义](../../DATASET.md)*
