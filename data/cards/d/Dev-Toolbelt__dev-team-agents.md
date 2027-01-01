# Dev-Toolbelt/dev-team-agents

⭐ 10 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Dev-Toolbelt/dev-team-agents) · 组织维护

**为 Claude Code/Codex/opencode 组织多 agent 软件开发流程的 harness**

面向软件开发的多 agent 编排层（harness）：18 个 agent 覆盖发现、设计、实现、质量门与文档全生命周期，配套计划门禁、生命周期 hooks、评审路由与校验器；项目自身规则优先于 agent 规则。运行形态为桌面应用（macOS/Windows）与 CLI，后者通过 brew/winget/脚本安装，依赖 Python 3 驱动渲染引擎与 JSON 合并。安装器自动附带 rg、fd、jq、gitleaks、semgrep 等辅助工具，提交前做密钥扫描。注意 README 声明尚未发布正式签名版本，自动更新依赖的签名发布尚未落地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 18 个 agent 覆盖开发全生命周期：发现、设计、实现、质量门、文档
- 计划门禁阻止未批准的静默执行，hooks 强制会话记忆
- 桌面应用含 Static site 新项目向导与后台并行 runs
- 提交前密钥扫描（gitleaks）与静态安全分析（semgrep）

## 适用场景

- 用多个角色化 agent 管理从规划到评审的日常开发流程
- 用 Auto Pilot 在离开电脑时继续运行已批准的任务
- 一键生成客户静态站的简报、设计系统与原型布局

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Multi-agent development harness** — a harness for organizing AI agents in software development. Stack-agnostic, pr
> L13: 18 agents cover the full development lifecycle: discovery, design, implementation, quality gates, and documentation
> L21: 3. The app checks git, Python and your AI provider (Claude Code, Codex or opencode), and offers to fix what it can

## 星数曲线

```mermaid
xychart-beta
    title "Dev-Toolbelt/dev-team-agents 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `2b27821bd5ce` · [字段定义](../../DATASET.md)*
