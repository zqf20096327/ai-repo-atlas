# FareedKhan-dev/explainable-weights

⭐ 5 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/FareedKhan-dev/explainable-weights) · [官网](https://medium.com/@fareedkhandev/building-explainable-ai-with-agents-that-write-every-weight-7e13d904dae0) · 个人维护

**用 AI agent 以可读代码手写 transformer 权重的论文配套代码库**

复现可解释权重空间编程方法的仓库：一个 AI agent（Qwen3.7-Max）以代码形式逐条写出小型 transformer 的全部权重，禁止训练，由固定评估器打分。附带 wsp 包（agent 循环、任务、模板网络）、从头构建的可解释性测试，以及重建论文各结果的脚本（L77-85），并与论文自身 agent 的运行结果逐项对照（L37-41）。CPU 即可运行，测试不调用模型（L57）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 以代码逐条写入 11,450 个权重，无训练过程
- 每个非零权重归类为七种功能，解释程序可逐 prompt 预测网络输出（L29-30）
- 评估分 visible/hidden/extra 三组独立 prompt 集（L174-176）
- agent 循环对接任意支持工具调用的 OpenAI 兼容端点（L92-96）

## 适用场景

- 复现论文中的权重空间编程实验与各项数值
- 亲自跑 agent 循环，让模型为小任务手写网络权重
- 对训练出的黑盒模型做 switch-off 与 integrated gradients 分析

## 场景标签

`编码 Agent` `模型评测` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L14: *Interpretable weight-space programming builds transparent transformers and brain encoding models*: an AI
> L66: │   ├── agent.py            the weight-writing loop, with the paper's prompts, targets and stopping rule
> L92: The loop talks to any OpenAI-compatible chat completions endpoint that supports tool calls:

## 星数曲线

```mermaid
xychart-beta
    title "FareedKhan-dev/explainable-weights 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-04 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `4ad8fb6dd7aa` · [字段定义](../../DATASET.md)*
