# e-fiuza/llm-tone

⭐ 4 · Python · 推送 2026-12-21 · [GitHub](https://github.com/e-fiuza/llm-tone) · 个人维护

**检验提示词语气是否影响 Claude 准确率的 12,000 提示评测项目**

一项预注册的评测实验：用 12,000 个提示（200 道 SuperGPQA 选择题 × 5 种语气 × 4 个模型 × 3 次重复）测量从敌意到热情的提示语气是否改变 Claude 模型的答题准确率。每题以不同语气短语开头、其余内容一致，每次调用使用全新会话、空系统提示，由 Python 解析器确定性判分（无 LLM 评审）。问题筛选与语气短语生成由 Gemini 完成，分析与代码在采集前提交。仓库含全部原始响应、预注册协议与复现脚本。限制：仅单轮调用、英语选择题、effort=low。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12,000 个提示覆盖 5 种语气 × 4 个 Anthropic 模型 × 3 次重复
- 预注册分析计划，采集前提交代码，确定性 Python 判分
- Bootstrap 置信区间与随机符号翻转置换检验（Holm 校正）
- 仓库包含全部 12,000 条响应的 JSONL 与汇总 JSON

## 适用场景

- 复现或扩展提示语气对 LLM 准确率影响的评测
- 参考其预注册评测方法学与统计流程
- 研究输出 token 数随语气变化的探索性指标

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: El Gato, a Brazilian streamer, went viral for swearing at his AI agents, and a lot of people started debating whethe
> L37: To avoid biasing the results, each call runs in a fresh conversation with no tools, no MCP servers, and an empty sy

## 星数曲线

```mermaid
xychart-beta
    title "e-fiuza/llm-tone 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `163dd8891adb` · [字段定义](../../DATASET.md)*
