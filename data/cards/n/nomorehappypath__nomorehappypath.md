# nomorehappypath/nomorehappypath

⭐ 44 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/nomorehappypath/nomorehappypath) · [官网](https://nomorehappypath.com) · 个人维护

**面向个人开发者的多智能体软件交付系统，内置流程治理**

开源的 AI 智能体软件交付框架：按软件公司结构组织 Product、QA、Engineering、Security、Review、CTO、Release、Finance 等角色，由 Codex CLI、Claude Code CLI 与可选的 Gemini（Antigravity）CLI 承担构建、审查与决策角色，要求审查方来自与构建方不同的厂商。核心机制包括先写测试并锁定、代理不可直接编辑的任务看板、跨厂商独立审查、26 步六阶段流程、操作系统级沙箱与 Mission Control 界面。要求 macOS 13+/Linux、Python 3.9+、git 及至少两个 CLI 并已登录，运行在用户自己的订阅账户上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Builder/Reviewer/CTO 三角色可分别指定 Codex、Claude 或 Gemini，审查方必须来自不同厂商
- 测试先行并锁定，代理不可直接编辑看板，仅能通过受控命令变更
- 操作系统级沙箱隔离代理（不保护用户主目录其他文件）
- Mission Control 网页界面以英文展示每步状态、成本与证据

## 适用场景

- 用已有 AI 订阅账户在本地编排多个编码代理完成商业软件项目
- 要求独立第三方代理交叉审查 AI 生成代码的团队
- 需要需求确认、锁定测试与交付证据留痕的自动化开发流程

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: NoMoreHappyPath (nomorehappypath.com) is an open-source delivery system for building commercial software with AI age
> L82: - **A team of agents.** A builder, an independent reviewer from a different AI company, and a CTO that watches the 
> L84: - **A board that agents cannot directly edit.** Tasks, contracts, reviews and their backups are written only by the

## 星数曲线

```mermaid
xychart-beta
    title "nomorehappypath/nomorehappypath 星数(近 11 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 20 --> 46
    line [22, 25, 26, 29, 37, 40, 41, 42, 43, 44, 44]
```

2026-11-15 22 → 2026-12-11 44（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `49ccb8e49994` · [字段定义](../../DATASET.md)*
