# Hanyuyuan6/remote-gpu-trainer

⭐ 43 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Hanyuyuan6/remote-gpu-trainer) · 个人维护 · 中文 README

**让编程 agent 在租用 GPU 上无人值守跑完并核验深度学习实验**

一个面向 Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot 的 Agent Skill：用户一次性批准目标、预算与机型，agent 先在本机 CPU 预演启动命令，再在租用 GPU 上启动训练；节点自行执行健康检查、超时看门狗、训练与关机，run 结束前核验 checkpoint（哈希、安全加载、重新评测）后才释放机器。支持 AutoDL、RunPod、vast.ai、Lambda、Paperspace 等平台及任意 SSH 机器，通过 SKILL.md 与分平台 profiles 驱动 torchrun/accelerate/DeepSpeed。仅 AutoDL profile 来自作者实测；不提供跨云比价与 spot 故障转移。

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

- 无人值守 run 生命周期：健康探针、启动门、超时看门狗、自动关机与断点续跑
- 交付前三重核验：哈希一致、安全加载、重新评测
- 各平台计费停止操作对照表（关机/terminate/destroy）与释放前读回核验
- CPU 小数据预演与 GPU 等数据时间检测的预检机制

## 适用场景

- 在 AutoDL 限定预算内训练配置并取回最优 checkpoint
- 并行跑多组消融实验并核对差异
- spot 实例中断后从最新 checkpoint 续训
- 论文投稿前对实验数字做协议级核对

## 场景标签

`模型训练` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L10: remote-gpu-trainer is an Agent Skill for Claude Code, Codex, Cursor, Gemini CLI and GitHub Copilot. You approve the
> L84: The skill drives `torchrun`, `accelerate` and DeepSpeed rather than replacing them. It does not compare prices acro

## 星数曲线

```mermaid
xychart-beta
    title "Hanyuyuan6/remote-gpu-trainer 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-04", "2026-12-11"]
    y-axis "stars" 41 --> 44
    line [42, 43, 43]
```

2026-11-12 42 → 2026-12-11 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4b790ee1b899` · [字段定义](../../DATASET.md)*
