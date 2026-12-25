# lujih/webnovel-writer-opencode

⭐ 236 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/lujih/webnovel-writer-opencode) · [官网](https://wnw.cszxorx.dpdns.org) · 个人维护 · 中文 README

**网文作者的 AI 长篇连载创作系统，运行于 OpenCode**

基于 lingfengQAQ/webnovel-writer 重构的 OpenCode 插件式系统，面向长篇中文网文创作，声称解决 AI 连载中的「遗忘」「幻觉」「风格漂移」问题。核心机制包括三层 RAG 上下文、故事合约引擎、SSOT 事件溯源、Graph-RAG 实体图谱、6 维度审查管线与三层记忆系统，支持 200 万字量级连载。通过 npm 安装到 OpenCode 工作区后以斜杠命令使用，依赖 Node.js ≥22、Python 3.10+ 与 OpenCode 2.x，需自行配置 Embedding 与 LLM API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层 RAG 上下文 + Graph-RAG 实体图谱 + SSOT 事件溯源保持长篇一致性
- 6 维度结构化审查管线与 Code Checker 硬约束阻断
- 叙事预报生成 2-5 个候选未来分支，选支后追加章纲
- 内置 Playwright 发布通道适配番茄/七猫平台

## 适用场景

- 连载超长篇网文时保持伏笔、角色与世界规则的一致性
- 通过斜杠命令完成从大纲规划到平台发布的写作全流程
- 为番茄/七猫平台撰写符合平台风格的章节并发布

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L52: Webnovel Writer for OpenCode 是一个面向长篇中文网文的 AI 辅助写作系统。它通过分层 RAG 检索、故事合约引擎和结构化质量审查，解决 AI 在连载创作中的"遗忘"和"幻觉"问题，支持从项目初始化到平
> L110: 所有功能通过 OpenCode 的斜杠命令调用：
> L153: - **项目说明**：本仓库同时提供 `CLAUDE.md`（**正本**）与**逐字节镜像**的 `AGENTS.md`（由 `sync-agents-md` 生成，CI 校验一致）。OpenCode 2.x 优先用同目录的 

## 星数曲线

```mermaid
xychart-beta
    title "lujih/webnovel-writer-opencode 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-25", "2026-11-28", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 225 --> 237
    line [226, 227, 228, 229, 230, 231, 232, 233, 234, 236]
```

2026-11-18 226 → 2026-12-25 236（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a685fb96d03a` · [字段定义](../../DATASET.md)*
