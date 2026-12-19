# edujbarrios/trainlens

⭐ 58 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/edujbarrios/trainlens) · 个人维护 · 中文 README

**为 ML 训练者从 notebook 与保存的运行中生成确定性诊断证据与报告**

TrainLens 是 Python/Jupyter 库：读取 notebook 变量或便携 run JSON 中的指标历史，本地归一化指标、区分训练/验证/测试集，生成确定性发现、训练曲线图与报告，无需跟踪服务器。三种使用模式：本地确定性分析（无需 API key）、Agent Mode（为 Codex/Claude/Cursor 等外部 agent 准备带 ID 的证据并核验引用）、可选的直接 LLM 报告（通过 OpenAI 兼容端点）。提供 CLI 比较 run 并按阈值检查回归。它不训练模型、不做 AutoML，PyTorch 等训练框架需自装。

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

- 本地确定性分析与绘图，无需 API key 与跟踪服务器
- Agent Mode 为外部 agent 提供带 ID 证据并核验引用是否存在
- 可选直接 LLM 报告：OpenAI 兼容端点，支持本地 Ollama/vLLM/llama.cpp
- CLI 比较 run JSON 并按阈值检查回归

## 适用场景

- 训练后在 notebook 中直接分析指标曲线与异常
- 让编码/研究 agent 基于带 ID 证据解读训练过程
- 比较两次实验并检查指标是否回退
- 通过本地或托管 LLM 生成训练报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L47: 2. **Analyze locally:** normalize metrics, distinguish training/validation/test, and generate deterministic finding
> L60: TrainLens prepares evidence with IDs for an external agent (such as Codex, Claude, or Cursor). The agent proposes a

## 星数曲线

```mermaid
xychart-beta
    title "edujbarrios/trainlens 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-16", "2026-12-19"]
    y-axis "stars" 20 --> 61
    line [23, 25, 26, 27, 32, 58, 58]
```

2026-11-20 23 → 2026-12-19 58（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d997b0b9c25a` · [字段定义](../../DATASET.md)*
