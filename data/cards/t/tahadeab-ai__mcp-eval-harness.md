# tahadeab-ai/mcp-eval-harness

⭐ 3 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/tahadeab-ai/mcp-eval-harness) · [官网](https://huggingface.co/spaces/tahadhiab/mcp-eval-leaderboard) · 个人维护

**MCP 工具调用与 agent 可靠性的双语本地评测框架**

面向 Model Context Protocol 工具调用、agent 可靠性与安全的评测框架：提供 AR/EN 双语 YAML 基准套件（50 例核心 + 20 例纯阿拉伯语）、可断点续跑的异步 runner、Mock 与 OpenAI 兼容双模型适配器，以及 4 层评分。输出任务成功率、pass@k、工具选择准确率、schema 合规率、幻觉工具率、假成功率、拒绝率与阿英分差等指标，并对失败案例按失败阶段与 14 类错误码确定性归因。通过 pip 安装，CLI 快速上手。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双语（阿拉伯语/英语）基准套件与 ar_en_gap_pp 分差指标（bootstrap 95% CI）
- 14 类失败代码与失败阶段确定性归因
- 覆盖安全与 prompt-injection 的 unsafe_action_rate / abstention_f1 指标
- 验证结果数据集与 leaderboard 对外发布

## 适用场景

- 评测 MCP 工具调用 agent 的可靠性与安全性
- 对比模型在阿拉伯语与英语任务上的表现差距
- 本地复现 LLM benchmark 结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: A **bilingual (Arabic/English)**, **local-first**, **deterministic** evaluation framework for **Model Context Protoc
> L16:     Adapter["Model Adapter (Mock / OpenAI-Compatible)"] <--> Runner
> L33: |`task_success_rate`|Fraction of `(task_id, lang, trial)` cases passing all 4 grading layers|

## 星数曲线

```mermaid
xychart-beta
    title "tahadeab-ai/mcp-eval-harness 星数(近 2 点)"
    x-axis ["2026-12-25", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `996057d5e8f6` · [字段定义](../../DATASET.md)*
