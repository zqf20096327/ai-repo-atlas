# microsoft/ArgusAgent

⭐ 165 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/microsoft/ArgusAgent) · [官网](https://argusbot.cn) · 组织维护 · 中文 README

**持久化多智能体运行时：为长周期研究与工程任务提供可暂停续跑的编排**

Argus 是微软开源的多智能体运行时，以 Manager/Planner/Engineer/Reviewer 四角色分工执行长周期任务：保留任务、检查点、决策与证据等状态，执行与验证分离，可从已验证进度恢复而非从头开始。它通过既有的编码代理 CLI（Copilot、Codex、Claude Code 等 8 种）作为后端运行，不要求单独账号；提供终端驾驶舱、Web UI（支持中英文）、Windows 桌面宿主及 Telegram/飞书机器人接入，支持 Docker 可选的 Harbor 评测集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四角色运行时：Manager、Planner、Engineer、Reviewer 职责与权限分离
- 持久状态：任务、检查点、Skills 与证据跨会话和运行时升级保留
- 8 种后端 CLI：Copilot CLI、Codex、Claude Code、OpenCode、Grok Build、Qoder、DeepSeek Harness、Pi
- Web UI 支持英文与简体中文，可经 SSH 或局域网（bearer token 保护）访问

## 适用场景

- 需要数天持续推进、可暂停续跑的研究或工程项目
- 让工程实现与独立审查分离的多智能体协作流程
- 在远程服务器上运行代理并通过 Web UI 或聊天机器人远程查看进度

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Long-running agent work that can plan, execute, verify, pause, and continue beyond a single model turn.
> L33: |**Four-role runtime**|Manager, Planner, Engineer, and Reviewer have distinct authority and responsibilities.|
> L36: |**Multiple backends**|Run with GitHub Copilot CLI, Pi, Codex CLI, Claude Code, OpenCode, Grok Build, Qoder, or Dee

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/ArgusAgent 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-25", "2026-12-30"]
    y-axis "stars" 151 --> 166
    line [152, 153, 154, 155, 157, 158, 160, 161, 162, 163, 165]
```

2026-12-01 152 → 2026-12-30 165（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `b29a0dab2bba` · [字段定义](../../DATASET.md)*
