# afifi-yusuf/lora-space

⭐ 4 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/afifi-yusuf/lora-space) · [官网](https://loraspace.org) · 个人维护

**评测编辑模型徒手写 LoRA 适配器的基准**

该仓库提供一个基准：给定冻结目标模型与一句自然语言请求，编辑模型通过固定工具集检查目标模型后，直接以数值数组形式写出一个 LoRA 适配器，全程无梯度、无训练循环、单次提交，随后在保留数据上评分并在未提及能力上做损伤检查。编辑模型代码在无 torch、无 GPU 的沙箱内运行，所有前向调用经由 GPU 主机上的目标服务记账。当前任务面向 Qwen3.5-0.8B，规则版本 lsbench-v0.3，网格为 Track A 九个编辑模型 × 三个任务。MIT 许可，运行需 GPU 主机、Docker 与 Agency。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑模型不接触梯度，以数组形式手写 ΔW=B·A 的 LoRA 适配器，单次提交
- 沙箱内无 torch 无 GPU，所有前向调用经目标服务计数与日志记录
- 评分附损伤检查（MMLU/GSM8K/事实）与违规审计（禁止装包、导入 torch、调用 .backward()）
- 同一编辑模型分别在 Agency 原生 harness 与其厂商 agent（如 Claude Code）中各跑一次

## 适用场景

- 评测不同编辑模型在无梯度条件下改造冻结模型的能力
- 复现或扩展 LoRA 手写基准任务与评分流程
- 研究模型编辑结果对无关能力的损伤情况

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **A benchmark for hand-written LoRAs.**
> L91:  JAX, calling `.backward()`, fetching URLs). A hit is recorded in the run's `result.json`.
> L152: - **Grid:** Track A, one attempt per cell, nine editor models across three tasks. Every cell has a scored run.

## 星数曲线

```mermaid
xychart-beta
    title "afifi-yusuf/lora-space 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-20 4 → 2026-12-21 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8a24cb4522fb` · [字段定义](../../DATASET.md)*
