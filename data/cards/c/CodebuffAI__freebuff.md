# CodebuffAI/freebuff

⭐ 15,184 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/CodebuffAI/freebuff) · [官网](https://freebuff.com) · 组织维护

**面向开发者的免费 AI 编码 agent，覆盖桌面/CLI/浏览器与部署**

提供多形态的 AI 编码 agent 产品线：桌面端（macOS/Windows/Linux）本地并行运行编码 agent、终端 CLI（npm 安装）、浏览器工作区（零安装编码与部署）、全栈网站/应用构建器，以及个人 AI 助手 Buffy。机制上采用 9 个专用子 agent 分工处理上下文收集、规划、编辑、研究、工具执行与自审，桌面端用 git worktrees 隔离并行任务。免费无限使用由应用内广告资助，数据会用于广告与模型训练；也可接入用户已有的 Claude Code/Codex 与 ChatGPT 订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面/CLI/浏览器/移动端多形态编码 agent
- 9 个专用子 agent 的多 agent 编排框架与 @codebuff/sdk
- 内置免费模型目录（含 DeepSeek V4.1 Flash，1M 上下文）
- 并行 agent 用 git worktrees/云 VM 隔离，内置托管部署与数据库

## 适用场景

- 在终端或桌面并行运行编码 agent 修改我的项目
- 零安装地在浏览器里构建并托管全栈应用
- 免 API key 免费用编码模型做代码生成

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The largest, best-funded free AI coding agent, used by over 1.1 million developers.** Free unlimited usage of powe
> L63: Freebuff uses 9 specialized subagents instead of sending every task through one model and one prompt. Depending on 
> L87: ## Agent framework

## 星数曲线

```mermaid
xychart-beta
    title "CodebuffAI/freebuff 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 14672 --> 15230
    line [14718, 14743, 14809, 14858, 14911, 14955, 15016, 15055, 15088, 15108, 15140, 15156, 15184, 15184]
```

2026-12-16 14,718 → 2026-12-29 15,184（+466）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5fe95406287e` · [字段定义](../../DATASET.md)*
