# hwl668/Scientific-learning-skills-

⭐ 15 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/hwl668/Scientific-learning-skills-) · 个人维护 · 中文 README

**给 Claude/Codex 等 Agent 用的诊断式学习教学 Skill 集**

面向 Agent 宿主（Claude Code、Codex 等）的结构化 Markdown Skill 集合，共 9 个子 Skill 加 1 个总入口，覆盖代码学习、零基础、模糊理解、深化、解题、错题、单词、背诵与学习计划。核心流程为诊断→干预→验证→迁移，附本地 Python 运行时提供路由、SM-2 风格复习调度、可选 SQLite 记忆库与静态结构评分工具。基础功能仅需 Python 3.10+ 标准库、无需模型密钥；README 明确声明尚未提供真实用户学习效果证据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 9 个子 Skill + 总入口，覆盖诊断→干预→验证→迁移流程
- SM-2 风格间隔复习调度与可选 SQLite 记忆库
- Prompt Compiler 可为不支持 Skill 的平台合成指令
- 内置 eval.py 静态结构评分与回归样例

## 适用场景

- 让 Claude Code/Codex 带我读一个代码仓库并出练习
- 自己做题总卡住，想让 AI 先诊断哪里没懂再讲
- 背单词、背大题，按间隔复习法安排到期复习
- 两个月学完线性代数，拆阶段排任务

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L47: 同一个问题，「讲得多」和「教得好」是两回事。本项目把**诊断 → 干预 → 验证 → 迁移**做成可组合的 Agent Skills，让模型先判断学习者卡在哪，再决定说什么：
> L91: |"带我学这个代码仓库，讲框架、练关键代码、检查掌握"|`code-learning` — Codex agent + 本地工具 + 可追溯学习会话|
> L248: Skills 本质是结构化 Markdown 指令集。在支持 Agent Skills 的宿主中可以加载 Skill 目录；其他平台可用 Prompt Compiler 合成指令。加载方式、模型能力与工具权限都会影响实际遵循效果

## 星数曲线

```mermaid
xychart-beta
    title "hwl668/Scientific-learning-skills- 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c39e327cb35b` · [字段定义](../../DATASET.md)*
