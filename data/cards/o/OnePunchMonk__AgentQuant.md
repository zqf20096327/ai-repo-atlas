# OnePunchMonk/AgentQuant

⭐ 237 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/OnePunchMonk/AgentQuant) · 个人维护

**量化研究 agent 的实验测试台架：记录失败证据并检验改进**

AgentQuant 是面向研究型 agent 的实验测试框架：生成候选量化策略、回测评估，并将成功与失败的尝试连同出处存入带时点可见性规则的记忆库，供后续实验选择与策略比较。提供 CLI 与演示脚本，可离线在合成价格上运行，无需 API key；可选 llm/data/backtest/regime 扩展接入模型提供方。README 明确指出基于证据的自适应改进尚未被对照实验证实，演示结果为诊断性、非交易绩效基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记录失败与成功尝试的试验台账与时点记忆检索
- 冻结/随机/网格/记忆/变异五种搜索策略基线与时间序切分
- 运行清单、trace、episode 包与研究备忘录的导出回放
- 演示离线运行于合成价格，无需 API key

## 适用场景

- 检验 agent 选实验的能力是否随证据积累而改进
- 对量化策略生成流程做可复现的回测与失败复盘
- 比较不同搜索策略在候选实验上的表现

## 场景标签

`金融量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: AgentQuant is a research harness for agents that propose experiments, test them, and use recorded evidence to choose
> L43: Optional extras include `llm` for model providers and web research, plus `data`, `backtest`, and `regime`; see pypr

## 星数曲线

```mermaid
xychart-beta
    title "OnePunchMonk/AgentQuant 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 215 --> 239
    line [217, 218, 220, 221, 222, 224, 228, 237]
```

2026-10-27 217 → 2026-11-29 237（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `d74459ad6519` · [字段定义](../../DATASET.md)*
