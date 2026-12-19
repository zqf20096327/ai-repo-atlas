# Hanyuyuan6/remote-gpu-trainer

⭐ 43 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Hanyuyuan6/remote-gpu-trainer) · 个人维护 · 中文 README

**给编程 agent 用的技能：在租用 GPU 上无人值守跑完深度学习实验**

以 Agent Skill 形式分发，装入 Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot 等 agent 的技能目录后，由 agent 执行深度学习实验全流程：先在本机 CPU 预演启动命令，再在租用 GPU 机器上无人值守运行，带超时关机、崩溃续跑、结果哈希与 checkpoint 独立核验、按平台区分的计费/释放策略，并在花费或协议变化前征询用户。仅 AutoDL 配置来自作者实跑，其他平台配置来自官方文档与社区报告；不比较云价格、不做 spot 故障转移（README 指向 SkyPilot/dstack）。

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

- CPU 预演 + 数据管道检查 + 六项投稿前预检的验证流程
- 无人值守运行：超时关机、每 run 监视器、崩溃后同命令续跑
- 按平台记录真正停止计费的操作（AutoDL/RunPod/vast.ai/Lambda/Paperspace 等）
- checkpoint 交付前经读回、哈希、安全加载、重评测三重核验

## 适用场景

- 在 AutoDL 等租用 GPU 上按预算跑训练并取回 checkpoint
- 并行跑多组消融实验并核对差异是否真实
- spot 实例或进程崩溃后续跑训练而不丢进度
- 论文实验前核对对比协议与指标证据文件

## 场景标签

`编码 Agent` `模型训练` · 领域:编码与开发

## 证据(README 行号)

> L10: remote-gpu-trainer is an Agent Skill for Claude Code, Codex, Cursor, Gemini CLI and GitHub Copilot. You approve the
> L84: The skill drives `torchrun`, `accelerate` and DeepSpeed rather than replacing them. It does not compare prices acro
> L121: remote-gpu-trainer 是一个 Agent Skill，适用于 Claude Code、Codex、Cursor、Gemini CLI 和 GitHub Copilot。目标、预算和机型你批一次，agent 先在本

## 星数曲线

```mermaid
xychart-beta
    title "Hanyuyuan6/remote-gpu-trainer 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-04", "2026-12-19"]
    y-axis "stars" 41 --> 44
    line [42, 43, 43]
```

2026-11-20 42 → 2026-12-19 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c4411984a780` · [字段定义](../../DATASET.md)*
