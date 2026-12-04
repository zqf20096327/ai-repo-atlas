# HeshamFS/materials-simulation-skills

⭐ 96 · Python · Apache-2.0 · 推送 2026-11-15 · [GitHub](https://github.com/HeshamFS/materials-simulation-skills) · [官网](https://www.skills.sh/heshamfs/materials-simulation-skills) · 个人维护

**为 AI 编码 agent 提供计算材料学与数值模拟技能集合**

提供 24 个遵循开放 Agent Skills 标准的技能，覆盖数值方法、模拟工作流、HPC 部署、验证与确认（V&V）、FAIR 数据、鲁棒性与材料本体等 8 个类别，可在 Claude Code、Codex、Cursor 等 20+ 工具中使用。每个技能是指令加经测试的小脚本，agent 按需自动加载；所有脚本可手动运行核验，规则标注来源（如 ASME V&V20）。README 声明尚未证明带技能的 agent 科学回答更优。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个技能覆盖 8 个类别（数值、工作流、HPC、V&V、本体等）
- 遵循开放 Agent Skills 标准，兼容 20+ agent 工具
- 每个脚本经单元/集成/解析基准/负对照测试并有 CI 覆盖
- 提供 mss CLI 列出、打包安装与手动运行技能脚本

## 适用场景

- 让 agent 检查时间步长/网格的数值稳定性与收敛性
- 生成 SLURM 脚本并诊断 HPC 运行时问题
- 为模拟数据做 FAIR 可复现性打包
- 对求解器不收敛等失败做跨代码的失败分诊

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L7: Agent Skills
> L18: **24 skills** cover numerical methods, simulation workflows, HPC deployment, verification and validation, FAIR data

## 星数曲线

```mermaid
xychart-beta
    title "HeshamFS/materials-simulation-skills 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-22", "2026-12-03", "2026-12-04"]
    y-axis "stars" 82 --> 97
    line [83, 84, 93, 94, 95, 96, 96]
```

2026-11-01 83 → 2026-12-04 96（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `96dc9458f7ae` · [字段定义](../../DATASET.md)*
