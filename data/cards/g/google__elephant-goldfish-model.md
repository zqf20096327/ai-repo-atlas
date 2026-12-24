# google/elephant-goldfish-model

⭐ 28,083 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/google/elephant-goldfish-model) · [官网](https://egm.dev) · 组织维护

**给编码 agent 的设计与评审插件：上下文起草+失忆评审**

EGM 是面向 AI 编码助手的开源插件：'Elephant' 角色持有项目上下文并起草规格文档，'Goldfish' 评审者在不携带先前对话的全新子代理上下文中审查草稿与引用源码，用于暴露未言明的假设与盲点；用户负责权衡并批准规格。内置起草与设计评审工作流，另有 review-loop、drift report、bootstrap 等技能。默认处理 docs/designs/ 下的单文件 Markdown（零外部 CLI），可选支持 OpenSpec Change bundles。限制：评审需能创建全新子代理的会话，且不替代代码评审与测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Goldfish 评审者在无先前对话的全新子代理上下文中检查草稿
- 分阶段评审，每阶段写入报告文件并由用户决定是否继续
- drift report 将文档与当前源码逐份比对并输出差异报告
- 支持 Antigravity、Claude Code、Codex 等多种宿主安装

## 适用场景

- 在实现前评审设计文档，找出与代码不符的计划
- 对现有 README/PR 计划做快速对照代码的评审
- 检查文档与代码库的漂移并决定更新哪一侧
- 从想法出发与 agent 讨论并起草软件规格

## 场景标签

`多智能体` `提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L11: Develop ideas with context and review documents with fresh eyes. EGM is an open-source plugin for AI assistants.
> L13: **Elephant** holds your project context and drafts the specification. **Goldfish** reviewers examine the draft and 
> L133: Goldfish reviews require fresh subagent contexts. If your agent cannot create them, EGM stops the review. A review

## 星数曲线

```mermaid
xychart-beta
    title "google/elephant-goldfish-model 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 21873 --> 28647
    line [22437, 23022, 23209, 23380, 23645, 23983, 24251, 24508, 24696, 24956, 25259, 25492, 25898, 26452, 26661, 26848, 26961, 27066, 27228, 27323, 27481, 27578, 27637, 27744, 27838, 27956, 28083]
```

2026-11-25 22,437 → 2026-12-24 28,083（+5,646）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `17501fe3ad91` · [字段定义](../../DATASET.md)*
