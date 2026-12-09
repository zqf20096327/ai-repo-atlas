# edujbarrios/trainlens

⭐ 32 · Python · NOASSERTION · 推送 2026-11-10 · [GitHub](https://github.com/edujbarrios/trainlens) · 个人维护

**面向 ML 训练者的训练运行本地分析与报告库**

TrainLens 从 Python/Jupyter notebook 或已保存的训练运行中读取指标与训练状态，在本地进行归一化、训练/验证/测试区分并生成确定性发现，可输出报告、绘制训练曲线、比较运行并检查回归阈值。它不训练模型、不需要跟踪服务器。提供三种使用模式：本地确定性分析、面向外部 Agent 的证据上下文构建与引用校验、以及可选的 OpenAI 兼容端点直接 LLM 报告；本地分析与 Agent 模式无需 API key。以 PyPI 包分发，支持 Python 3.11–3.14。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地确定性分析无需 API key，不训练模型、不需要跟踪服务器
- Agent Mode：为外部 Agent 构建带 ID 的证据上下文并校验其引用
- 可选通过 OpenAI 兼容端点（含 Ollama/vLLM/llama.cpp）生成 LLM 报告
- 便携 run JSON 支持离线比较实验与回归检查（compare/check 命令）

## 适用场景

- 在 Jupyter notebook 中直接分析当前训练的指标与曲线
- 保存 run JSON 后离线比较两个实验或检查是否回归
- 把训练证据交给外部编码/科研 Agent 生成下一步计划
- 配置托管或本地 LLM 端点生成训练分析报告

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L5: TrainLens analyzes metrics and training state from Python/Jupyter notebooks or saved runs. It produces local, determ
> L41: There are three ways to use TrainLens:
> L45: |**Local analysis**|TrainLens deterministic analyzers|None|

## 星数曲线

```mermaid
xychart-beta
    title "edujbarrios/trainlens 星数(近 9 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-09"]
    y-axis "stars" 19 --> 33
    line [20, 21, 22, 23, 25, 26, 27, 32, 32]
```

2026-11-10 20 → 2026-12-09 32（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e45ced700119` · [字段定义](../../DATASET.md)*
