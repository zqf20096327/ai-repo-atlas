# ericwang915/agent-hive

⭐ 34 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ericwang915/agent-hive) · [官网](https://ericwang915.github.io/agent-hive/) · 个人维护 · 中文 README

**统一调度多个编码 CLI agent 的开源 Mac 应用**

Agent Hive 是一款开源 Mac 应用，把 Claude Code、Codex、Gemini CLI、Cursor Agent 等编码 CLI 作为 'bee' 统一管理：为每个 agent 提供角色、记忆、技能与工作文件夹，支持相互交接任务、跨引擎审查循环（最多三轮）、Queen 自动分派、定时与事件触发自动化，以及基于 git worktree 的分支工作区与浏览器操作。复用用户已有的 CLI 登录与订阅，无需 API key，无服务器无遥测。仅支持 macOS 12+，需 PATH 中至少存在一个受支持的 CLI。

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

- 把 Claude Code、Codex、Gemini CLI、Cursor Agent 等并排运行并互相交接任务
- Queen 组长自动分派工作，@mention 可手动指定；审查循环最多三轮
- 定时/GitHub 事件触发自动化，带每日预算上限
- 基于 git worktree 的工作区、diff 批注、提交与 PR 流程

## 适用场景

- 在一个窗口里同时管理多个编码 agent 并让它们协作
- 让一个引擎写的代码由另一个引擎审查后合并
- 设置定时任务让 agent 在离开时继续处理 GitHub 事件
- 复用已有的 Claude/ChatGPT 订阅而不额外申请 API key

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L4: A free, open-source Mac app that runs Claude Code, Codex, Gemini CLI, Cursor Agent and others side by side, lets the
> L17: Each agent is a **bee**: a coding CLI with a name, a role, a memory and a folder to work in. Talk to one, chain a f
> L19: It uses the CLIs and logins you already have, including a Claude or ChatGPT subscription. There is no account, no s

## 星数曲线

```mermaid
xychart-beta
    title "ericwang915/agent-hive 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-22", "2027-01-02"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-12-04 32 → 2027-01-02 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fb9621cfbede` · [字段定义](../../DATASET.md)*
