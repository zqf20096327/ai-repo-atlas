# Silicon-Sojourners/AutoReRep

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Silicon-Sojourners/AutoReRep) · 组织维护 · 中文 README

**面向科研者的神经表示诊断多智能体框架**

AutoReRep 是用于探索性表示分析、模型机制诊断与证据驱动改进的多智能体框架。基于手工审阅 252 篇论文整理的 150 个数学方法结构化知识库，agents 将研究问题转化为可检验假设，选择互补分析方法、设计实验与阴性对照，并由独立证据审计器核验声明；证据不足时可收窄问题、修改假设或推迟干预，干预变更须通过独立对照试验。提供本地 Web 工作台（Python 3.12 + Node.js）、离线方法检索脚本与可装入 Codex/Claude Code 的技能包，自主研究需模型 API key 与 Docker 沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 150 个数学方法的结构化知识库，记录假设、适用条件、对照要求与结论边界
- 方法选择、实验设计、证据审计分工的多智能体流程
- 本地 Web 工作台与离线 CKA 方法卡检索脚本
- 技能可安装到 Codex 或 Claude Code 在已有项目中使用

## 适用场景

- 为表示分析研究问题匹配合适的数学方法并设计对照实验
- 在模型变更前核验证据是否足以支持干预决策
- 在 Codex/Claude Code 项目中复用方法知识库技能

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L73: AutoReRep is a multi-agent framework for exploratory representation analysis, diagnosis of model mechanisms and evi
> L87: Given a model, data and task objective, AutoReRep translates the research question into testable hypotheses about t
> L95: **To explore the library**, follow step 1 and try the local search. **To run the workbench**, continue through step

## 星数曲线

```mermaid
xychart-beta
    title "Silicon-Sojourners/AutoReRep 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 8
    line [4, 5, 7, 7]
```

2026-12-26 4 → 2026-12-31 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `1c554d7e4f6c` · [字段定义](../../DATASET.md)*
