# MHKhan50/agent-uncertainty-wire

⭐ 10 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MHKhan50/agent-uncertainty-wire) · 个人维护

**可复现的多智能体置信度校准合成基准与研究代码**

围绕一个研究问题构建的合成基准：二分类决策任务中三个异质模拟 Agent 的置信度聚合规则（五种子×2,500 场景）比较，含校准/过自信两种置信度机制、五种聚合策略及 Accuracy/Brier/ECE 指标。仅用 Python 标准库，无需 pip 安装，提供浏览器 UI 一键复现，并附带独立实验目录（置信度膨胀、相关错误、基于 Ollama 本地 LLM 的真实置信度实验）。作者明确声明其为合成基准，不代表真实 LLM 系统的安全性验证。代码 MIT、数据 CC BY 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种置信度聚合策略与标签多数投票基线的对比
- 校准/过自信双机制与 Agent 级 logistic 校准器
- 标准库实现，浏览器 UI 一键复现全流程
- 附加基于 Ollama 本地模型（qwen2.5:3b、llama3.1:8b）的真实实验

## 适用场景

- 复现 Agent 置信度聚合与校准对比研究
- 作为教学示例演示 Brier/ECE 等校准诊断指标
- 在其代码结构上扩展自研的聚合规则实验

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L19: In a controlled binary-decision task with heterogeneous agents, how do simple confidence aggregation rules compare 
> L21: This is a **synthetic benchmark**, not an evaluation of real LLMs or proof that a real agent system is safe.
> L79: |`src/`, `run_all.py`|Five rules for combining three agents' confidence|simulated|

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/agent-uncertainty-wire 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `dbca8fdede01` · [字段定义](../../DATASET.md)*
