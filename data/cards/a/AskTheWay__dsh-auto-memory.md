# AskTheWay/dsh-auto-memory

⭐ 148 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AskTheWay/dsh-auto-memory) · 个人维护 · 中文 README

**给 DeepSeek Harness agent 加持久记忆的插件，纯 Markdown 存储**

DeepSeek Harness（dsh）的原生记忆插件：agent 每个会话结束后自动整理对话为新记忆，以带 YAML frontmatter 的 Markdown 文件存储于本地，无服务器、无嵌入模型。核心机制为四态信任机（candidate/verified/disputed/superseded）加逐字证据引用，仅用户可在面板中授予 verified；每次注入写入审计日志，另有健康看板、注入预算与会话快照。限制：依赖 dsh 宿主，需 Node 环境运行 demo 脚本。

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

- 四态信任机：记忆出生即 candidate，带逐字证据引用，仅用户可授予 verified
- 零服务器零嵌入，记忆为可手工编辑、可 grep、可 git 管理的普通 Markdown 文件
- 每次注入留审计日志，健康看板暴露未验证/僵尸/冲突记忆
- 与 Claude Code 双向迁移：只读导入、可逆撤销，导出为 AGENTS.md 片段

## 适用场景

- 让 dsh coding agent 跨会话记住我的技术栈、偏好和项目背景
- 审计 agent 每次注入了哪些记忆、是否可信
- 把 Claude Code 里积累的记忆搬到 dsh，且能随时撤回

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L23: > DeepSeek Harness — native,
> L81: `dsh-auto-memory` closes that gap natively:
> L182: Every request, one system-prompt section (order 4000) carries the index —

## 星数曲线

```mermaid
xychart-beta
    title "AskTheWay/dsh-auto-memory 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 136 --> 149
    line [142, 144, 145, 146, 147, 140, 142, 137, 139, 138, 140, 147, 148, 148]
```

2026-12-03 142 → 2027-01-01 148（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b1da841acfcc` · [字段定义](../../DATASET.md)*
