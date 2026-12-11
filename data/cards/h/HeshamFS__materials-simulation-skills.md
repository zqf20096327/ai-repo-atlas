# HeshamFS/materials-simulation-skills

⭐ 97 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/HeshamFS/materials-simulation-skills) · [官网](https://www.skills.sh/heshamfs/materials-simulation-skills) · 个人维护

**为 AI 编码 agent 提供计算材料学与数值仿真的技能包**

按开放 Agent Skills 标准打包的 24 个技能，覆盖 8 个类别：数值方法（稳定性、网格、收敛、求解器）、仿真工作流、SLURM/HPC 部署、V&V 验证确认、FAIR 数据与材料本体（CMSO/ASMO）。每个技能是指令加经测试的小脚本，agent 按需自行加载；脚本也可通过 `mss` CLI 手动运行复核。支持 20+ agent 工具，规则引用 ASME V&V20 等来源；README 声明尚未证明 agent 借此给出更好的科学答案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个技能分 8 类，覆盖数值方法、V&V、HPC、FAIR 数据与本体
- 遵循开放 Agent Skills 标准，兼容 20+ 工具（Claude Code、Codex、Cursor 等）
- 技能脚本经单元/集成/解析基准测试并在 CI 运行，文档数值与代码断言一致
- 脚本可脱离 agent 手动运行（mss run）以复核结果

## 适用场景

- 让编码 agent 检查时间步长/网格的数值稳定性与收敛性
- 生成 SLURM 脚本并诊断 HPC 运行时问题
- 为仿真数据做 FAIR 可复现性打包
- 评估任意技能在各类 agent CLI 上的表现

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L18: **24 skills** cover numerical methods, simulation workflows, HPC deployment, verification and validation, FAIR data
> L29: A skill is a folder of instructions plus small, tested scripts. Your agent finds it on its own and loads it only wh

## 星数曲线

```mermaid
xychart-beta
    title "HeshamFS/materials-simulation-skills 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-22", "2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 82 --> 98
    line [83, 84, 93, 94, 95, 96, 97, 97]
```

2026-11-12 83 → 2026-12-11 97（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f747d77b2382` · [字段定义](../../DATASET.md)*
