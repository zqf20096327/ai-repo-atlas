# KerberosClaw/kc_ai_skills

⭐ 82 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/KerberosClaw/kc_ai_skills) · 个人维护 · 中文 README

**给 Claude Code/Codex 用户的中文优先 agent 技能合集（26+6 个）**

一个 AI agent 技能合集，收录 26 个本仓库技能与 6 个插件技能，遵循 Claude Code 的 SKILL.md + scripts 约定，并声明概念上框架无关、可配合任何支持技能/提示加载的 LLM 客户端使用。技能覆盖工作流路由、文档对齐、论文写作链（选题/实验/写作/校对）、Markdown 转 PDF/PPT、PRD 与 Azure DevOps 工作项拆分、代码评审门禁等；部分技能打包为插件，通过 plugin marketplace 一键安装。README 标注部分技能为实验性，并给出面向本地与可信局域网环境的安全提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个自包含技能加 6 个插件技能，含 workflow-router 入口路由
- 插件（doc-qa、owl）捆绑技能与所需 MCP 服务器，一步安装
- 论文全流程链：paper-topic/paper-experiment/paper-write/paper-proof
- 繁体中文优先，含 rewrite-tw 台湾用语审校技能

## 适用场景

- 在 Claude Code 或 Codex 中为开发流程加载现成技能
- 把现有代码库生成技术文档与运维手册
- AI 实验论文的选题、实验设计、写作与校对
- 把会议记录整理成 PRD 并拆分为 DevOps 工作项

## 场景标签

`提示工程` `代码审查` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L7: A collection of AI agent skills that solve real problems — not "summarize this PDF" kind of skills, but "scan my rep
> L9: > Skills follow the Claude Code skill convention (SKILL.md + scripts/), but the concepts are framework-agnostic. Thi
> L28: **Start here:** Workflow diagrams, document roles, and the complete skill map. One maintained guide covers the 26 s

## 星数曲线

```mermaid
xychart-beta
    title "KerberosClaw/kc_ai_skills 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2027-01-01", "2027-01-02"]
    y-axis "stars" 79 --> 83
    line [80, 81, 82, 82]
```

2026-12-04 80 → 2027-01-02 82（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `319dd25ef27c` · [字段定义](../../DATASET.md)*
