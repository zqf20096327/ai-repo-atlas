# SWE-agent/mini-swe-agent

⭐ 10,901 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/SWE-agent/mini-swe-agent) · [官网](https://mini-swe-agent.com) · 组织维护

**约100行代码的命令行编码 agent，用于解决 GitHub issue**

由 SWE-bench/SWE-agent 团队开发的极简软件工程 agent：agent 类核心约 100 行 Python，仅以 bash 作为唯一工具（不依赖模型 tool-calling 接口），动作通过 subprocess.run 独立执行，对话历史完全线性，便于调试与微调。通过 litellm 等接入多种模型，支持本地环境与 docker/podman/singularity/apptainer/bubblewrap 等沙箱部署。提供 mini CLI、批量推理、Python 绑定与轨迹浏览器，SWE-bench verified 得分超过 74%。面向需要可读、可改 agent 脚手架的开发者与研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅以 bash 为工具、线性消息历史的极简 agent 设计
- 通过 litellm/openrouter/portkey 接入各类模型
- 支持本地及 docker/podman/singularity/apptainer 等沙箱运行
- 提供 CLI、批量推理、Python 绑定与轨迹浏览器

## 适用场景

- 在命令行中让 agent 帮我修复仓库的 GitHub issue
- 做微调或强化学习实验，避免绑定到复杂 agent 脚手架
- 作为 SWE-bench 类评测的基线系统运行批量推理

## 场景标签

`编码 Agent` `模型评测` `强化学习` `微调` · 领域:编码与开发

## 证据(README 行号)

> L3: # The minimal AI software engineering agent
> L21: - **Minimal**: Just some 100 lines of python for the agent class (and a bit more for the environment,
> L117: pip install uv && uvx mini-swe-agent

## 星数曲线

```mermaid
xychart-beta
    title "SWE-agent/mini-swe-agent 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 10045 --> 10978
    line [10122, 10143, 10160, 10178, 10213, 10250, 10287, 10305, 10320, 10361, 10398, 10463, 10496, 10514, 10530, 10549, 10581, 10603, 10659, 10687, 10695, 10708, 10743, 10799, 10831, 10870, 10901]
```

2026-11-27 10,122 → 2026-12-26 10,901（+779）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6c90c521ed63` · [字段定义](../../DATASET.md)*
