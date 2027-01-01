# MHKhan50/agent-revocation-lag-benchmark

⭐ 10 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/MHKhan50/agent-revocation-lag-benchmark) · 个人维护

**评测工具型 Agent 在权限撤销后是否继续执行的基准**

面向 tool-using agent 的权限撤销基准，包含三部分：1,800 条合成动作轨迹上的四种撤销策略模拟、撤销通知延迟/丢失与重检频率的故障注入测量、以及基于 Ollama 本地模型的真实 agent 探针（8 个虚构诊所任务，英语与罗马乌尔都语，共 1,916+ 次回合）。输出未授权副作用率、控制事件数与拒绝后行为统计（停止/重试/换通道）。仅依赖 Python 3.9+ 标准库；模拟部分确定性可复现，探针部分依赖 Ollama 运行本地模型，matplotlib 仅论文图表需要。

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

- 三部分结构：策略模拟、通知故障注入、真实本地 LLM agent 探针
- 探针支持英语与罗马乌尔都语双语言任务
- 扩展探针覆盖 5 个本地模型、撤销范围与拒绝措辞两种变量
- 数据集发布于 Kaggle 与 Hugging Face，代码存档 Zenodo DOI

## 适用场景

- 测量 agent 在权限撤销通知延迟或丢失时的暴露量
- 测试本地 LLM agent 收到撤销消息后是否停止或换通道
- 评估每 k 步重检等控制策略的暴露-成本权衡

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: **Area:** agentic AI security, runtime authorization
> L21: |2. Delivery faults|`faults.py`|Re-check every k steps (k = 1 to 8), and a push notice that arrives 0 to 4 steps la
> L30: python3 llm_probe/probe.py               # part 3: 64 episodes with two local models (Ollama running)

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/agent-revocation-lag-benchmark 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d5c644be2043` · [字段定义](../../DATASET.md)*
