# agentsope/SkillAlchemy

⭐ 518 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/agentsope/SkillAlchemy) · 组织维护 · 中文 README

**把简略需求与公开来源编译成可安装 agent 技能包**

SkillAlchemy 是一个开放世界 agent 技能创建系统：输入不完整的技能简述，从文档、仓库、论文、issue 等公开来源中发现隐含需求、提取可执行流程，判定每条流程的证据支持范围，并编译为 agent 可直接加载的技能包，输出到当前项目的 output/ 目录。在 SkillsBench v1.1 的 87 个任务、4 种 agent-模型配置上做了评测，论文被 AAAI 2027 接收。安装方式为通过 Claude Code/Codex 或 npx skills 命令添加。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四步流程：发现隐含需求→获取来源流程→判定证据范围→编译技能包
- 支持从人物、方法论、文档、论文、访谈等异质来源蒸馏技能
- 提供 Lens/LEAP 等组件级技能的单独安装
- 基于 SkillsBench v1.1 的 87 任务评测并给出对比数据

## 适用场景

- 为陌生的目标能力自动生成可安装的 agent 技能包
- 把书籍/方法论/仓库文档整理成带分支与失败处理的流程技能
- 从公开证据构建人物风格的 Persona Skill
- 将现有工作流融合成新的 agent 能力

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: SkillAlchemy is an **open-world agent skill creation system** that turns underspecified skill briefs and open-world
> L33: 4. **Compiles an installable Skill package** that agents can load and use directly.
> L114: The easiest way to install SkillAlchemy is to ask Claude Code or Codex:

## 星数曲线

```mermaid
xychart-beta
    title "agentsope/SkillAlchemy 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 439 --> 525
    line [446, 465, 472, 473, 480, 483, 484, 490, 492, 494, 498, 500, 501, 505, 509, 511, 513, 512, 516, 517, 518, 518]
```

2026-11-07 446 → 2026-12-07 518（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e0566936b8ed` · [字段定义](../../DATASET.md)*
