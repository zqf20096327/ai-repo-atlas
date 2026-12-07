# wecode-ai/Wegent

⭐ 897 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/wecode-ai/Wegent) · [官网](https://wecode-ai.github.io/wegent-docs) · 组织维护 · 中文 README

**人机协作的开源自托管 AI 工作空间：围绕 Issue 分派与交付任务**

Wegent 将团队成员、AI agent 与个人分身组织在同一 Issue 周围：描述目标、分派工作、执行任务并交付结果，讨论、执行记录与交付物保持在同一上下文中。产品形态包括 Wegent Desktop（Electron 本地编码工作台，可直接操作文件、命令、测试与 diff）、Wegent Web/Backend（浏览器协作、远程 agent、知识服务与调度，可自托管 Docker 部署）。agent 可复用模型、提示词、Skills、知识与工具组合；本地运行无需 Backend 登录，分身与自动处理需授权与人工确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Desktop/Web/Backend 三形态，Web 与 Backend 支持 Docker 自托管
- agent 可组合模型、提示词、Skills、知识与工具，支持本地/远程/服务端执行器
- 个人分身（Beta）按配置职责接收工作并保留人工干预确认
- 含知识索引检索、文档解析转换与 Rust 任务执行器等子服务

## 适用场景

- 团队围绕 Issue 把任务分派给成员或 agent 并追踪交付
- 在本地项目用 Codex 工作台执行编码任务并审查 diff
- 自托管部署团队协作、权限与模型管理

## 场景标签

`编码 Agent` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L14: Wegent brings team members, AI agents, and personal stand-ins together around the same Issue: describe a goal, assi
> L45: - **Reusable agents and execution targets** — Combine models, prompts, Skills, knowledge, and tools. Run tasks loca
> L46: - **Self-hosting** — Deploy Wegent Web and Backend so your team can manage access, permissions, models, scheduling,

## 星数曲线

```mermaid
xychart-beta
    title "wecode-ai/Wegent 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-02", "2026-12-07"]
    y-axis "stars" 875 --> 899
    line [877, 885, 886, 887, 888, 889, 890, 891, 893, 894, 897, 897]
```

2026-11-07 877 → 2026-12-07 897（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ef7de515ad34` · [字段定义](../../DATASET.md)*
