# study8677/openrsi

⭐ 3 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/study8677/openrsi) · 个人维护 · 中文 README

**让 AI Agent 在沙盒中自改代码并自我进化模型的开源 RSI 引擎**

将递归自我改进拆分为双轨：Harness-RSI 在模型权重冻结下进化 agent 代码、提示词、工具与工作流；Model-RSI 通过自生成轨迹、可验证奖励（RLVR/GRPO/STaR/DPO）与自动化后训练循环更新权重。核心科学循环为「提案→沙盒执行→验证评分→门控归档」，设计原则要求每次自改由确定性执行或隔离评测判定，禁止修改评分器与保留集。所有候选改动在受资源、网络与时间限制的沙盒中执行，运行产生可检 traces、diffs 与 seeds。离线审计仅依赖 Python 标准库，GPU 训练走独立 Colab 工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双轨架构：Harness-RSI（冻结权重进化外层代码）+ Model-RSI（LoRA/全量权重自进化）
- 沙盒隔离执行候选改动，资源/网络/时间受限，评估器不可变
- 归档实验记录包含否定结果、被拒代次与未完成 Phase 5/6 的标注
- 离线审计脚本仅用 Python 标准库，零训练或在线推理即可复验归档结果

## 适用场景

- 让 coding agent 在沙盒中自动重写自身代码并通过测试验证
- 在开源小模型上跑 self-play 与 RLVR 后训练实验
- 审计与复现已归档的自我改进实验结果

## 场景标签

`编码 Agent` `微调` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L9: > An open-source **Recursive Self-Improvement (RSI)** engine — let your AI Agent rewrite its own code, verify in san
> L13: 1. **Harness-RSI** — Evolving everything *around* the model (agent code, prompts, tools, memory, workflows, and sea
> L48: Both tracks share the same core scientific loop: **Propose → Execute in Sandbox → Verify & Score → Gate & Archive**

## 星数曲线

```mermaid
xychart-beta
    title "study8677/openrsi 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4406d4f93918` · [字段定义](../../DATASET.md)*
