# HeshamFS/materials-simulation-skills

⭐ 100 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/HeshamFS/materials-simulation-skills) · [官网](https://heshamfs.github.io/materials-simulation-skills/) · 个人维护

**为 AI 编码 agent 提供计算材料学数值仿真技能包**

以 Agent Skills 标准组织的 24 个技能（8 类），覆盖数值稳定性、线性和非线性求解器、网格生成、收敛性研究、V&V、HPC 作业与仿真工作流编排。每个技能由指令说明加经测试的小脚本组成，agent 选取技能后以用户参数运行脚本并解释结果；提供 mss CLI 按 agent/捆绑包安装，并带三层评测 harness（115 案例、131 检查、725 断言）。README 明确声明尚未证明 agent 加载这些技能后科学回答更优。Apache 2.0，Python 3.10-3.12。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 24 个技能/8 类，含稳定性检查、求解器选择、网格生成、HPC 作业诊断
- 技能=指令+经测试脚本，脚本输出可手工复现（如 CFL 数计算）
- pip 提供 mss CLI，可按 agent 与捆绑包安装技能
- 三层评测 harness：文档数字由 CI 断言校验，规则注明来源（ASME V&V20 等）

## 适用场景

- 运行前检查时间步长是否满足 CFL 稳定性条件
- 为 Ax=b 选择求解器与预条件子并诊断收敛停滞
- 生成 SLURM sbatch 脚本或排查集群作业失败原因
- 按 FAIR 原则打包仿真输入输出以便他人复现

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16:  Agent Skills standard
> L23: A skill is a folder of instructions plus small, tested scripts. Your agent finds the right one on its own, runs its
> L36: This works with Claude Code, Codex, Cursor, GitHub Copilot, Antigravity and other tools that follow the open Agent 

## 星数曲线

```mermaid
xychart-beta
    title "HeshamFS/materials-simulation-skills 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 94 --> 101
    line [95, 96, 97, 98, 99, 100, 100]
```

2026-12-02 95 → 2026-12-31 100（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `f1c61380e20f` · [字段定义](../../DATASET.md)*
