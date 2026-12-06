# Hanyuyuan6/remote-gpu-trainer

⭐ 43 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/Hanyuyuan6/remote-gpu-trainer) · 个人维护 · 中文 README

**让编码 Agent 在租用 GPU 上安全训练并守护检查点与计费**

以 SKILL.md 形式交付的 Agent Skill，供 Claude Code、Codex、Cursor 等编码 Agent 加载，用于在 AutoDL、RunPod、vast.ai、Lambda、Paperspace 等云平台及任意 SSH 机器上启动、监控、恢复和停止训练。机制包括：本地 CPU 预演启动命令、检查点原子写入并在销毁实例前经 SHA-256 校验读回、按平台计费规则选择真正停表的动作、按症状查询 OOM/NaN/挂起等故障。以 git clone 安装，无需托管服务，仅需 Python 3 运行自带检查脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 销毁实例前检查点须经独立读回、哈希校验、安全加载与指标复算并获用户确认
- 按平台档案记录计费规则（如 AutoDL 停机 15 天自动释放、RunPod 停机卷按 2× 计费）
- 本地 CPU 微型数据预演完整训练流程，避免租机后才发现脚本错误
- 覆盖 9 个 GPU 云平台及 Slurm/Kubernetes/Colab/Kaggle 的 SSH 档案

## 适用场景

- 在 AutoDL 等租用 GPU 上训练模型并在结束后取回校验过的检查点
- RunPod spot 实例中断后从检查点恢复训练
- 在多台 vast.ai 实例上并行跑消融实验
- 排查训练中出现的 NaN、OOM 或指标异常

## 场景标签

`MLOps` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L12: remote-gpu-trainer is an Agent Skill for Claude Code, Codex and other coding agents. It lets your agent launch, mon
> L66: remote-gpu-trainer is a skill, not a CLI or an SDK: a `SKILL.md` your agent loads, plus reference docs and script t
> L68: 1. **Learn the platform first.** The agent reads one platform profile and tells you its conveniences and danger clo

## 星数曲线

```mermaid
xychart-beta
    title "Hanyuyuan6/remote-gpu-trainer 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-12-04", "2026-12-06"]
    y-axis "stars" 41 --> 44
    line [42, 43, 43]
```

2026-11-06 42 → 2026-12-06 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `05494ea15fec` · [字段定义](../../DATASET.md)*
