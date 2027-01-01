# 4kanksh/routewise

⭐ 3 · Python · 推送 2026-12-28 · [GitHub](https://github.com/4kanksh/routewise) · 个人维护

**多智能体研究助手：小型微调路由器编排搜索/阅读/写作/核查**

以 LangGraph 编排的多智能体研究助手，包含搜索网页、读取页面为带引用笔记、撰写报告、事实核查四类 agent，最终输出带 [n] 引用的研究报告。核心机制是用三种可互换路由器决定下一步：大 LLM（教师/基线）、手写规则、以及在大 LLM 路由决策日志上微调的约 66M 参数 DistilBERT 分类器，据称在同等平均得分下减少约 40% 的 LLM 调用。配套 MLflow 跟踪、评测脚本、训练数据生成脚本与 Hugging Face Space Docker 部署说明；需要模型 API key 才能实际运行，Windows 路径过长有已知注意事项。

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

- 三种可互换路由器：大 LLM、规则、微调 DistilBERT（~66M 参数）
- 搜索/阅读/写作/事实核查 agent 流水线，输出带引用报告
- MLflow 记录训练与评测，含成功率、引用有效率、成本等指标
- 附训练数据生成与路由器训练脚本（4GB 显存 GPU 或免费 Colab/Kaggle 可跑）

## 适用场景

- 输入研究问题，自动检索并生成带引用的研究报告
- 复现/对比 LLM、规则、微调小模型三种路由策略的评测
- 学习如何把 LLM 路由决策蒸馏为小型分类器
- 在 Hugging Face Space 上以 Docker 方式部署多智能体应用

## 场景标签

`多智能体` `模型评测` `微调` `MLOps` · 领域:Agent 开发

## 证据(README 行号)

> L3: A multi-agent research assistant whose orchestration is done by a **small fine-tuned router model**
> L12: question ──► │ ROUTER ──► search ──► ROUTER ──► read ──► ROUTER ──► write ──► ROUTER ──►  │──► cited report
> L17: - **Agents** (`src/routewise/agents.py`): search the web, read pages into cited notes, write the report, fact-check

## 星数曲线

```mermaid
xychart-beta
    title "4kanksh/routewise 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4b4977f471c9` · [字段定义](../../DATASET.md)*
