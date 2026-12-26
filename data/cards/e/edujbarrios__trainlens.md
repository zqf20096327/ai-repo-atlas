# edujbarrios/trainlens

⭐ 58 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/edujbarrios/trainlens) · 个人维护

**本地分析 ML 训练过程的诊断与报告库**

TrainLens 读取训练历史、notebook 状态与已保存的运行记录，在本地输出确定性诊断、曲线图与证据报告，无需追踪服务器或 API key。可诊断收敛性、泛化、不稳定与非有限值观测，支持实时监控回调、运行对比与校验点选择（trainlens compare/check 命令行），可导出 Markdown/PDF。能读取 Keras、Hugging Face Trainer、Lightning 与 PyTorch 的指标，但不安装这些框架也不代为训练模型。Agent Mode 与直连 LLM 报告为可选功能。Python 3.11–3.14，Apache-2.0。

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

- 本地确定性诊断，无需追踪服务器或 API key
- 读取 Keras/Hugging Face Trainer/Lightning/PyTorch 训练指标
- CLI 对比运行并按指标阈值校验（compare/check）
- 可选 LLM 报告支持本地服务器与 OpenAI 兼容 API

## 适用场景

- 诊断训练中出现的收敛或不稳定问题
- 对比基线与候选实验运行并选择校验点
- 在 Jupyter 中实时监控训练并导出报告
- 向 AI agent 提供训练证据供其分析

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L5: TrainLens analyzes training histories, notebook state, and saved runs. It
> L39: - **Monitor live:** use callbacks, structured alerts and bounded monitoring windows.
> L31: Keras histories, Hugging Face Trainer logs, Lightning and PyTorch metrics.

## 星数曲线

```mermaid
xychart-beta
    title "edujbarrios/trainlens 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-16", "2026-12-26"]
    y-axis "stars" 22 --> 61
    line [25, 26, 27, 32, 58, 58]
```

2026-11-27 25 → 2026-12-26 58（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `de0a207921b8` · [字段定义](../../DATASET.md)*
