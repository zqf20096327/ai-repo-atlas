# pndh/rundoc

⭐ 5 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/pndh/rundoc) · 个人维护

**监控 ML 训练进程，由 LLM 诊断故障并自动止损**

面向微调与训练任务的监控工具：逐行读取训练日志，由 LLM 判定异常（loss 爆炸、过拟合、NaN、任务停滞），说明原因并给出建议；可在保存 checkpoint 后自动停止异常训练。支持本地脚本管道接入、Hugging Face Trainer/TRL 回调、Modal 云端运行三种方式，提供 TUI 界面显示实时曲线与诊断，并在启动前检查脚本问题（无 checkpoint、无 eval、无超时）。后端经 OpenRouter/Mistral/Nebius/Meta 或自有 vLLM 服务器调用 LLM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式读取训练日志，LLM 判定 loss 爆炸/过拟合/NaN/停滞等故障
- 连续两次严重警告后保存 checkpoint 并自动停止训练
- 提供 TUI：实时曲线叠加警告、GPU 使用与最新诊断
- 启动前审查训练脚本（无 checkpoint/eval/timeout 问题）

## 适用场景

- 长时间微调任务夜间无人值守时自动止损
- 接入 Hugging Face Trainer 回调获得实时训练诊断
- 训练结束后统计成本并记录最终结局作为后续训练数据

## 场景标签

`微调` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: A doctor for your fine-tuning and training runs. rundoc reads the training log as it is written, and
> L4: an LLM tells you when something goes wrong (loss blowing up, overfitting, NaNs, a stalled job), why,
> L5: and what to do. It can stop a bad run for you after saving a checkpoint. Works locally, with the

## 星数曲线

```mermaid
xychart-beta
    title "pndh/rundoc 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-09 4 → 2026-12-19 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `cb77b2e124ac` · [字段定义](../../DATASET.md)*
