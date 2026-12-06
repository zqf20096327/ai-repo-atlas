# KerberosClaw/kc_ai_skills

⭐ 81 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/KerberosClaw/kc_ai_skills) · 个人维护 · 中文 README

**中文优先的 Claude Code/Codex agent skills 合集，覆盖开发工作流**

面向使用支持 skill/prompt 加载的 LLM 客户端的开发者，收录 26 个自包含 skill 文件夹（SKILL.md + scripts），按工作流入口、生成创作、文档演示、规格交付、工程纪律分组，另以 kc_ai_plugins 提供 doc-qa 与 owl 两个一键安装插件。skill 遵循 Claude Code skill 约定但概念与框架无关，支持云端或本地模型。许可为 MIT；README 标注其面向本地开发与可信局域网环境，未实现额外认证层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个 skill + 2 个插件（doc-qa/owl），通过 /plugin marketplace 一键安装
- skill 遵循 Claude Code 的 SKILL.md + scripts 约定，概念上框架无关
- workflow-router 作为入口，按问题类型分派到专职 skill
- 部分 skill 纯 prompt 驱动（如 prd-create），部分配套 Python 脚本

## 适用场景

- 推送前扫描仓库中泄露的 API key
- 把会议记录整理成结构化 PRD 并拆分为 Azure DevOps 工作项
- 把 Markdown 报告转成 PDF/PPTX 演示文稿
- 对繁体中文技术文案做只读校对报告

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: A collection of AI agent skills that solve real problems — not "summarize this PDF" kind of skills, but "scan my rep
> L9: > Skills follow the Claude Code skill convention (SKILL.md + scripts/), but the concepts are framework-agnostic. Thi
> L28: **Start here:** Workflow diagrams, document roles, and the complete skill map. One maintained guide covers the 26 s

## 星数曲线

```mermaid
xychart-beta
    title "KerberosClaw/kc_ai_skills 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-16", "2026-12-05", "2026-12-06"]
    y-axis "stars" 78 --> 82
    line [79, 80, 81, 81]
```

2026-11-06 79 → 2026-12-06 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `6a8c38fc5494` · [字段定义](../../DATASET.md)*
