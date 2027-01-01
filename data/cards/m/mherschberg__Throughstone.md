# mherschberg/Throughstone

⭐ 19 · Shell · BSD-3-Clause · 推送 2026-12-28 · [GitHub](https://github.com/mherschberg/Throughstone) · [官网](https://throughstone.org) · 个人维护

**架构优先的 AI 编码智能体项目脚手架与方法论模板**

一套以'架构先行'为核心的项目脚手架：用户提出想法后，由 Claude Code / Codex 等 AI 编码智能体通过访谈式会话生成架构文档与 ADR 决策记录，再拆分为 Phases→STEPs→substeps 的小单元供智能体在新上下文中逐步执行。包含 init.sh 安装向导（许可证、仓库布局、远程托管配置）、多人/多智能体协作约定（branch-per-STEP）。目标用户涵盖资深开发者、初级开发者与无编程经验的创业者；README 声明不适用于一次性原型或作业。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- kickoff 访谈将一页想法转化为架构文档与 ADR 决策记录
- 工作拆分为 Phases→STEPs→substeps，每步适配智能体独立执行
- 按经验水平与沟通风格双维度调节会话解释深度（Level 1-3）
- git clone / GitHub 模板获取后 ./init.sh 向导完成脚手架初始化

## 适用场景

- 用 AI 编码智能体从想法启动一个需要长期维护的新项目
- 为缺乏架构经验的开发者提供可复用的项目规划流程
- 团队中以 ADR 与分阶段 STEP 单元协作管理 AI 生成的代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A starting structure for building a software project *architecture-first*, with an AI
> L101: > **Requirements:** a POSIX shell (`bash`), `git`, and `perl` — `init.sh` uses `perl` for its

## 星数曲线

```mermaid
xychart-beta
    title "mherschberg/Throughstone 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-17", "2026-12-27", "2027-01-01"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-12-03 16 → 2027-01-01 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a0b23e2ab00e` · [字段定义](../../DATASET.md)*
