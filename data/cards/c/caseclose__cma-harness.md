# caseclose/cma-harness

⭐ 17 · Python · 推送 2026-11-18 · [GitHub](https://github.com/caseclose/cma-harness) · [官网](https://caseclose.github.io/cma-harness/) · 组织维护 · 中文 README

**面向多模态长程任务的记忆型 Agent 及其评测基准**

北大与腾讯微信视觉合作的学术项目：将视觉历史外化为情景视觉记忆（EVM），由认知检索引擎（CoRE）按当前对话轮选择性检索视觉片段，多模态执行控制器（MEC）判定每轮任务类型并路由到理解、生成、编辑或组合。配套 M2CA-Bench 基准（100 会话×20 轮、8 领域、4 难度层级、含难负样本设计）与 Unified Scenario Engine 训练数据管线。已发布研究代码（训练启动器、奖励函数、推理服务、评测脚本）；基准、训练数据与模型检查点声明待论文接收后公开。部分架构已上线微信小微 Agent 灰测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 情景视觉记忆（EVM）+ 选择性跨轮检索降低视觉 token 开销
- MEC 控制器按轮判定理解/生成/编辑/组合任务并路由
- M2CA-Bench：2,000 轮评测集，含难负样本与三档子集
- 研究代码含训练启动器、奖励函数、推理服务与评测脚本

## 适用场景

- 构建带视觉记忆的多轮多模态对话/编辑会话
- 评测 Agent 的长程多模态检索与跨轮一致性
- 复现/扩展多轮对话数据生成与 RL 训练流程

## 场景标签

`模型评测` `多模态` `图像生成` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L47: We introduce a **memory-centric multimodal agent** that externalizes visual history into **Episodic Visual Memory (
> L105: - **Selective cross-turn retrieval** — the *Cognitive Retrieval Engine (CoRE)* selects only the visual episodes re
> L111: The **Multi-turn Context Agent Benchmark (M2CA-Bench)** is a held-out evaluation set of **100 sessions × 20 turns 

## 星数曲线

```mermaid
xychart-beta
    title "caseclose/cma-harness 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-04 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `acfc9a7b252a` · [字段定义](../../DATASET.md)*
