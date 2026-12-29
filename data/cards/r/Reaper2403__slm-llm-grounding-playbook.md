# Reaper2403/slm-llm-grounding-playbook

⭐ 15 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Reaper2403/slm-llm-grounding-playbook) · 个人维护

**SLM 记录事实 + LLM 对话的语音助手架构方法指南**

一套语音助手的架构方法（playbook）：大模型负责即时对话，后台运行的小模型在对话过程中抽取用户说过的确认事实，存入共享的 ledger 列表，并在下一轮回传给大模型，以应对长对话中重复提问、遗忘答案、把猜测当事实的问题。附可运行的 starter SDK（Python）、playbook 全文、架构说明、微调建议、常见错误与可复用的 schemas/prompts。作者自述来自应急呼叫助手原型，尚未做基准测试。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双模型分工：LLM 对话 + SLM 后台抽取事实写入 ledger
- 慢的部分不阻塞回复，事实确认前不执行工具
- 提供 Python starter SDK 及可复用的 schemas/prompts/调度规则
- 覆盖微调时机、常见错误与应急呼叫/医疗/客服示例

## 适用场景

- 构建需要长对话不丢事实的语音助手
- 为呼叫/客服场景设计事实确认流程
- 参考其模式决定何时微调小模型

## 场景标签

`语音 Agent` `教程课程` · 领域:对话与助手

## 证据(README 行号)

> L42: - The playbook: the whole method, step by step
> L44: - Fine-tuning: when to train the small model, and how

## 星数曲线

```mermaid
xychart-beta
    title "Reaper2403/slm-llm-grounding-playbook 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8b944d313f86` · [字段定义](../../DATASET.md)*
