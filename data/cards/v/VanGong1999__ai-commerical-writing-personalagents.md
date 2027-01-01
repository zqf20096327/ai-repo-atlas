# VanGong1999/ai-commerical-writing-personalagents

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/VanGong1999/ai-commerical-writing-personalagents) · [官网](https://vangong1999.github.io/ai-commerical-writing-personalagents/docs-public/site/) · 个人维护 · 中文 README

**面向商业写作的多智能体工作台：从选题到投稿的可追踪流水线**

以 DeepSeek 等 OpenAI-compatible 模型为后端的多智能体写作系统，面向漫剧、短剧、长短篇网文与 IP 改编六种商业创作格式，提供选题、人物、大纲、正文、质检与投稿整理的分工协作流程。关键机制包括持久化 Job/AgentRun 与 Redis 队列实现断点恢复、Gate 质量门禁与 Done Contract 验收、分层记忆与项目 Bible 约束、版本校验与人工确认控制写入，支持 Web、飞书与 CLI 入口。当前处于 Early Preview，单机单用户架构，任务边界为 15 分钟/800 步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 148 个注册 Agent、137 项 Skill、82 个 Tools 的岗位化协作目录
- Gate 质量门禁与 Done Contract：程序检查字数、结构、占位符等交付条件
- Redis 队列、租约、心跳与 checkpoint 支持长任务暂停恢复
- 对照番茄、晋江、起点、七猫等平台公开榜单做选题与热点分析

## 适用场景

- 从一句灵感批量生成漫剧/短剧的分集大纲与剧本候选稿
- 网文长篇的卷章规划、正文续写与结构质检
- 采集公开榜单数据做选题与热点分析报告
- 通过飞书接收任务进度并确认关键写操作

## 场景标签

`AI 写作` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **把一句模糊灵感交给一支会拆题、会记忆、会协作、会自检、能从中断中恢复的 AI 写作创作团队，让选题、人物、大纲、正文、质检与投稿整理从分散聊天变成一条可追踪、可修改、可交付的创作流水线。**
> L308: - 可切换 DeepSeek、MiniMax、Ollama 等 OpenAI-compatible Provider；
> L16: > **148 个注册 Agent · 137 项 Skill · 82 个 Tools · 多种智能流水线 · 六种创作格式**

## 星数曲线

```mermaid
xychart-beta
    title "VanGong1999/ai-commerical-writing-personalagents 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 14
    line [3, 4, 5, 6, 7, 8, 11, 12, 13, 13]
```

2026-12-03 3 → 2027-01-01 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `391a1761c0a2` · [字段定义](../../DATASET.md)*
