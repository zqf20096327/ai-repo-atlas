# joshungpv/Zero-gpu-trainer

⭐ 4 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/joshungpv/Zero-gpu-trainer) · 个人维护

**让编程代理在 Colab/SSH GPU 上训练模型的 CLI 桥接工具**

面向 Claude Code、agy 等编程代理的命令行工具：代理在本地编写训练代码，zgpu 将其推送到 Google Colab、Kaggle 或 SSH GPU 主机执行，代码与模型经 Google Drive 持久化。提供会话级运行时复用（一次 Drive 授权）、--max-hours 自动停机、JSON 状态输出与退出码约定，并生成 AGENTS.md 指导代理调用。另有提示词驱动的流水线，按表格/文本/图像/检测模板用 Optuna 调参并评估。MIT 许可，Python 3.10+，通过安装脚本或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套命令多目标：Colab（默认）、Kaggle、~/.ssh/config 中的主机，适配器式扩展
- 为代理设计的接口：AGENTS.md、--detach、logs -f、status --json 与明确退出码
- 运行时上限（--max-hours）自动停止，避免遗忘的运行时持续占用
- 可选提示词流水线：LightGBM/TF-IDF/ResNet-18/YOLO 模板，Optuna 调参

## 适用场景

- 无本地 GPU 的笔记本上让编码代理远程训练模型
- 在 Colab 免费配额与 Kaggle 免费额度之间做训练任务备选
- 用自己的 SSH GPU 服务器或租用机跑训练并同步结果回本地
- 用一句话提示词完成表格/图像/检测任务的调参训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3:  One command set for coding agents to train on a GPU they don't have.
> L18: - **Built for agents.** Detached jobs, `zgpu logs -f`, `zgpu status --json` with clear exit codes, and an `AGENTS.m
> L19: - **One command set, many targets.** `-t colab` (default), `-t kaggle` for Kaggle's free GPU, `-t gpu0` for a Host 

## 星数曲线

```mermaid
xychart-beta
    title "joshungpv/Zero-gpu-trainer 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a87d97a95564` · [字段定义](../../DATASET.md)*
