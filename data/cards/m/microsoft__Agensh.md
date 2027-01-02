# microsoft/Agensh

⭐ 2,363 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/microsoft/Agensh) · [官网](https://aka.ms/Agensh) · 组织维护

**去中心化多 agent 协作框架：让 agent 团队协作完成任务**

微软开源的多 agent 协作 harness，自组织扩展至 1,024 个 agent：agent 自主发现并认领子任务、共享发现、验证结果、异步合并进度，无中央编排器。通过 Gitea 提供共享工作区、Mattermost 提供消息接口、共享上下文机制（改编自 DeLM）连接团队。以 agent skill 形式安装一次后，Claude Code、Codex 或 Copilot 可启动 agent 团队协作执行任务，每项任务在 Gitea 有独立仓库供查看进度。支持 Copilot、Codex、Claude Code、Pi 作为底层单 agent harness。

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

- 自组织多 agent 协作循环：认领子任务、验证结果、异步合并
- 扩展至 1,024 个 agent，无中央编排器
- 支持 Copilot/Codex/Claude Code/Pi 作为底层单 agent harness
- Gitea 共享工作区 + Mattermost 消息接口 + 共享上下文

## 适用场景

- 让 agent 团队协作完成大型编程或报告任务
- 观察 agent 团队通过 PR/Issues 分工解决子任务的过程
- 复现多 agent 与单 agent 的成本-性能对比实验

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L58: **Agensh is a self-organized multi-agent harness that scales to 1,024 agents.**
> L104: **Agensh defines the multi-agent cooperation loop.**
> L121: |`agensh/`|The agent skill: the installer, the launcher and the `agensh` command|agensh/README.md|

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Agensh 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 868 --> 2409
    line [996, 1000, 1001, 1003, 1004, 1013, 1017, 1020, 1022, 1028, 1036, 1050, 1555, 1689, 1750, 1801, 1852, 2016, 2083, 2116, 2167, 2195, 2265, 2281, 2281]
```

2026-12-03 996 → 2027-01-02 2,281（+1,285）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e836e82ffef6` · [字段定义](../../DATASET.md)*
