# microsoft/Resource2Skill

⭐ 678 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/microsoft/Resource2Skill) · [官网](https://aka.ms/Resource2Skill) · 组织维护

**把人类多模态资源蒸馏为可执行 agent 技能的框架**

微软开源的 Resource2Skill 框架：将教程视频、参考制品、文章、代码等人类资源蒸馏为可复用、可执行的 agent 技能，供软件 agent 浏览、组合并通过真实软件工具运行，产出网页、PPT、Excel、Blender 场景与 REAPER 风格音频。仓库包含可运行运行时与技能库，技能库发布于 Hugging Face；运行时读取 skills_wiki 与 skills_library 两类资产，通过 MCP 服务器与 CLI 驱动。需 Python 3.11，各领域需额外系统依赖（LibreOffice、fluidsynth 等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将人类创建的多模态资源蒸馏为可复用、可执行的 agent 技能
- 覆盖 web、PowerPoint、Excel、Blender、REAPER 风格音频多个领域
- 技能库发布于 Hugging Face，运行时含 skills_wiki 与 skills_library 两类资产
- 属于微软 AgentOpt 系列项目之一，获 Microsoft Global Hackathon 2026 奖

## 适用场景

- 为 agent 构建可浏览、可组合、可运行的技能库
- 用蒸馏出的技能生成 PPT、Excel、Blender 场景等产物
- 研究从人类教程到可执行技能的蒸馏流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: > 🧭 **Resource2Skill is part of the AgentOpt series**, which covers each part of an agent system: SkillLens · SkillO
> L18: Resource2Skill turns human-created resources (tutorial videos, reference
> L121: Resource2Skill is part of the **AgentOpt** series from Microsoft Research. Each project tackles one part of an age

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Resource2Skill 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 557 --> 686
    line [567, 571, 575, 584, 592, 609, 628, 630, 634, 636, 644, 646, 652, 653, 656, 658, 662, 663, 664, 665, 666, 673, 676, 676]
```

2026-12-03 567 → 2027-01-02 676（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5b7308f731cc` · [字段定义](../../DATASET.md)*
