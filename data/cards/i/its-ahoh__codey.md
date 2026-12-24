# its-ahoh/codey

⭐ 19 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/its-ahoh/codey) · [官网](https://its-ahoh.github.io/codey/) · 个人维护 · 中文 README

**多 agent 编排工作台：集中调度多种编码 agent CLI**

Codey 是面向已使用 Claude Code、Codex、OpenCode 等 coding agent CLI 的开发者构建的编排工作台：为每个项目划分工作区，以 bot 团队、流图（judge LLM 选边、分支/循环/暂停询问）和并行运行来组织多个 agent 的执行。可通过原生 macOS 应用、Telegram/Discord/iMessage 或系统级语音（本地 WhisperKit 或 OpenAI 兼容 API 转写）操作。本体不生成模型输出，而是接入与调度既有 agent CLI；要求已有 agent CLI 与账号，仅支持 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一编排 Claude Code、Codex、OpenCode、pi、Cursor CLI、Grok Build 等多个编码 agent
- 同一提示并行运行多个 agent 以比较结果
- bot 团队与流图：judge LLM 按自然语言条件选边，支持分支、回环修订与 [ASK_USER] 暂停
- 系统级语音听写：本地 WhisperKit（CoreML/ANE）或任意 OpenAI 兼容转写端点

## 适用场景

- 在不同项目间切换和集中管理多个编码 agent
- 同一任务并行跑多个 agent 对比产出
- 通过 Telegram/Discord 在手机上远程派发编码任务
- 将常用流程固化为 playbook 技能并定时自动执行

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L12: **A multi-agent workbench for coding agents.** Codey is one place to organize, switch between, and orchestrate Clau
> L14: Think of it less as a chat bridge and more as **the control plane for the coding agents you already use**. It runs 
> L41: - **Multiple coding agents**: Claude Code, OpenCode, Codex, pi, Cursor CLI, Grok Build (with session resume)

## 星数曲线

```mermaid
xychart-beta
    title "its-ahoh/codey 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-17", "2026-12-24"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-25 18 → 2026-12-24 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ccc5dfe9d34a` · [字段定义](../../DATASET.md)*
