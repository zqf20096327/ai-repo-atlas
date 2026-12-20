# Hanyuyuan6/remote-gpu-trainer

⭐ 43 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Hanyuyuan6/remote-gpu-trainer) · 个人维护 · 中文 README

**给编程 agent 用的技能：在租用 GPU 上无人值守跑深度学习实验并核验结果**

一个安装到 Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot 的 Agent Skill。用户一次性批准目标、预算与机型后，agent 先在本地 CPU 上完整预演启动命令，再在租用 GPU 机器上启动自跑流程：死守计时器、GPU/磁盘探针、run 队列、结果哈希与自动关机。交付前按六项预检查核对指标，checkpoint 需经哈希、加载、重评三重核验后才释放机器。按平台维护计费/关机行为档案，驱动 torchrun、accelerate 与 DeepSpeed 而非替换它们。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU 预演与六项投稿前预检，逐行对照原论文协议
- checkpoint 三重核验（哈希/安全加载/重评）后才释放机器
- 维护 AutoDL、RunPod、vast.ai、Lambda、Paperspace 等平台的计费与关机事实档案
- 支持自动断点续跑与多机并行 run

## 适用场景

- 在 AutoDL 等租用 GPU 上按预算跑训练并自动关机停费
- 并行跑多组消融实验并核对差异是否真实
- 中断的 run（如 spot 实例死亡）恢复进度
- 投稿前核对论文中引用的指标与证据文件一致

## 场景标签

`编码 Agent` `模型训练` · 领域:编码与开发

## 证据(README 行号)

> L10: remote-gpu-trainer is an Agent Skill for Claude Code, Codex, Cursor, Gemini CLI and GitHub Copilot. You approve the
> L84: The skill drives `torchrun`, `accelerate` and DeepSpeed rather than replacing them. It does not compare prices acro

## 星数曲线

```mermaid
xychart-beta
    title "Hanyuyuan6/remote-gpu-trainer 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-04", "2026-12-20"]
    y-axis "stars" 41 --> 44
    line [42, 43, 43]
```

2026-11-21 42 → 2026-12-20 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3fd6bd9d8ba9` · [字段定义](../../DATASET.md)*
