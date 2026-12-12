# kotama7/ARI

⭐ 10 · Python · MIT · 推送 2026-09-21 · [GitHub](https://github.com/kotama7/ARI) · [官网](https://kotama7.github.io/ARI/) · 个人维护 · 中文 README

**自主科研流程框架：从 Markdown 目标生成实验与论文**

ARI 是一个端到端自主科研自动化系统：用户以 Markdown 描述研究目标，系统生成假设、用 Best-First Tree Search 探索假设空间、运行实验并生成论文与可复现性报告。规模上覆盖本地进程到 SLURM 集群、本地 Ollama 到商业 API；通过 MCP 插件架构扩展技能（如 SLURM 提交、指标提取），并内置 claim-evidence 门控，论文中每条声明需对运行工件机器可验证后才能定稿。从源码克隆后运行 setup.sh 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Markdown 描述目标即可生成假设、实验与论文
- claim-evidence 确定性门控，拦截不可验证的论文声明
- MCP 技能插件架构，无需修改 ari-core 即可扩展到物理世界设备
- 支持从本地 Ollama（qwen3:8b）到商业 API 的 LLM 后端

## 适用场景

- 在笔记本上用本地模型跑第一个自主实验
- 在 HPC 集群上夜间并行搜索 50 个假设节点
- 为科研流程接入实验室硬件、机器人或传感器
- 生成带机器可验证声明的可复现论文

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L143: 1. **You describe the goal.** Write an experiment file. ARI reads it, generates hypotheses, runs experiments, and 
> L145: 3. **Deterministic tools, reasoning LLM.** MCP skills are pure functions. The LLM reasons; skills act.
> L31: |**LLM**|Local Ollama (qwen3:8b)|Commercial API (GPT-5, Claude)|

## 星数曲线

```mermaid
xychart-beta
    title "kotama7/ARI 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-30 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `5af8d298e028` · [字段定义](../../DATASET.md)*
