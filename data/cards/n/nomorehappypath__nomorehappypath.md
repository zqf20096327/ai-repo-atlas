# nomorehappypath/nomorehappypath

⭐ 48 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/nomorehappypath/nomorehappypath) · [官网](https://nomorehappypath.com) · 个人维护

**给开发者用编码 Agent 交付商业软件的治理系统**

开源的 AI 代理软件交付系统：以软件公司部门划分角色（产品规格、测试先行 QA、构建、跨厂商独立审查、安全审计、CTO、发布、支持、成本估算），将任务拆为 26 步六阶段流程，测试由平台锁定且构建方不可编辑，审查者不得来自构建方同一厂商。运行在用户已有的 Codex CLI、Claude Code CLI 与可选 Gemini CLI 账户上，提供 Mission Control 网页界面（127.0.0.1:8740）展示每步进展与费用。需 macOS 13+ 或 Linux、Python 3.9+、git 及至少两个 CLI；Linux 需 tmux 与 bubblewrap，沙箱依赖操作系统强制，README 明确不保护家目录内其他文件。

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

- 跨厂商独立审查：审查 Agent 永不来自构建方的同一家公司
- 测试先写先锁：QA 先写测试并证明其可失败，构建方不可编辑
- Mission Control 网页界面按步骤展示进展、成本与各 Agent 状态
- 每个 Agent 由操作系统级沙箱隔离，任务板仅平台软件可写

## 适用场景

- 用已有的 Claude/Codex 订阅按治理流程交付商业软件
- 要求独立第三方 AI 审查代码质量的开发流程
- 需要任务证据链与用户验收环节的 Agent 项目管理

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: NoMoreHappyPath (nomorehappypath.com) is an open-source delivery system for building commercial software with AI age
> L51: 1. **Check you have** macOS 13+ or Linux, Python 3.9+, git, and **any two** of the Codex CLI, Claude Code CLI and G
> L82: - **A team of agents.** A builder, an independent reviewer from a different AI company, and a CTO that watches the 

## 星数曲线

```mermaid
xychart-beta
    title "nomorehappypath/nomorehappypath 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 39 --> 49
    line [40, 41, 42, 43, 44, 45, 46, 47, 48, 48]
```

2026-11-26 40 → 2026-12-25 48（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `7ae85ce393b2` · [字段定义](../../DATASET.md)*
