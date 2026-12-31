# microsoft/Agensh

⭐ 2,265 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/microsoft/Agensh) · [官网](https://aka.ms/Agensh) · 组织维护

**可扩展至 1,024 个 agent 的去中心化多智能体协作框架**

Agensh 是一个自组织的多 agent harness：agent 异步地认领子任务、共享发现、验证结果并合并进度，无需中央编排器，通过 Gitea 共享工作区、Mattermost 消息接口和改编自 DeLM 的共享上下文机制协作。支持 Copilot、Codex、Claude Code、Pi 作为底层单 agent harness。README 给出 ProgramBench 与 Pandoc 任务上的实验数据，并提供实验复现指南；代码按 core/skills/tasks 三层组织，MIT 许可。README 未给出安装命令。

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

- 去中心化协作循环：认领子任务→执行→验证→异步合并，无中央编排器
- 规模至 1,024 agent，共享工作区/消息/上下文三项基础设施
- 支持 Copilot、Codex、Claude Code、Pi 作为底层单 agent harness
- 提供 Agensh 1.5 实验的端到端复现指南与引用信息

## 适用场景

- 在大量 agent 间协作完成大型程序重建任务
- 复现论文中的多 agent 与单 agent 对比实验
- 基于共享工作区与消息接口搭建自组织 agent 团队

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Agensh is a self-organized multi-agent harness that scales to 1,024 agents.**
> L74: We support Copilot, Codex,
> L75: Claude Code, and Pi as underlying single-agent harnesses.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Agensh 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 864 --> 2392
    line [991, 995, 996, 1000, 1001, 1003, 1004, 1013, 1017, 1020, 1022, 1028, 1036, 1050, 1555, 1689, 1750, 1801, 1852, 2016, 2083, 2116, 2167, 2195, 2265]
```

2026-12-01 991 → 2026-12-31 2,265（+1,274）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4733c249b307` · [字段定义](../../DATASET.md)*
