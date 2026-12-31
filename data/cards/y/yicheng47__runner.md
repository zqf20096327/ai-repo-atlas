# yicheng47/runner

⭐ 695 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yicheng47/runner) · [官网](https://runnersh.dev/) · 个人维护 · 中文 README

**让多个终端编码 agent 在同一终端界面协作的桌面多路复用器**

面向编码 agent 的终端多路复用器：将 Claude Code、Codex 等命令行 agent 置于同一界面，每个 agent 保留自己的 TUI 与快捷键，通过 crews（可复用角色配置）与 missions（共享任务流）协调多个 agent 交接工作并回传问题。原生桌面应用以 Rust/GPUI/libghostty-vt 构建，提供 runner CLI（--json 输出）、MCP/skills 管理、后台会话（runnerd）、Git diff 审查与手机端远程连接（本地网络或 Tailscale 配对，可选托管中继）。一级支持的 agent 由维护方测试并跟踪上游变更。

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

- 一级 agent 集成（Claude Code、Codex、Antigravity CLI、pi）由团队测试并跟踪上游变更
- crews/missions 机制：多 agent 共享指令、交接任务、在共享 feed 中提问
- runner CLI 支持脚本化启动 chat/crew，--json 结构化输出
- 后台服务 runnerd 保持会话存活，支持手机端端到端加密远程接入

## 适用场景

- 让编码与审查角色的 agent 组成 crew 完成一次配对编程任务
- 在侧栏审查 agent 产生的 Git diff
- 用手机查看/启动桌面上的 agent 会话

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Runner is a modern terminal multiplexer for coding agents.
> L81: - **Missions.** Give the crew one task. Agents hand off work and ask you questions in a shared feed. Open an agent’
> L105: |First-tier|Claude Code, Codex, Antigravity CLI, pi|The Runner team tests these integrations and tracks upstream C

## 星数曲线

```mermaid
xychart-beta
    title "yicheng47/runner 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 581 --> 705
    line [591, 592, 596, 600, 601, 600, 602, 616, 620, 622, 626, 631, 621, 623, 629, 638, 641, 644, 648, 651, 660, 665, 677, 682, 687, 695, 695]
```

2026-12-02 591 → 2026-12-31 695（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ec7addceab13` · [字段定义](../../DATASET.md)*
