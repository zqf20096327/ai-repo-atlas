# yicheng47/runner

⭐ 616 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/yicheng47/runner) · [官网](https://runnersh.dev/) · 个人维护 · 中文 README

**在同一任务中协同运行多个终端编码 agent 的桌面应用**

Runner 将 Claude Code、Codex、Antigravity CLI、pi 等 CLI 编码 agent 组成可复用的 crew，在同一 mission 中协作：每个 agent 在真实 PTY 终端中保持自己的 TUI，共享 mission feed 进行协调并向用户提问。提供 runner CLI（支持 --json）、后台服务 runnerd（关闭应用后 agent 会话仍在）、MCP/Skills 统一管理、远程控制（私有测试）、iOS 配套应用（需受邀私测，中继服务器目前仅限中国大陆）。支持 macOS（Apple Silicon/Intel）、Windows x64，Linux 处于 beta。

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

- 可复用 crew 与 .crew.toml/.role.toml 离线导入导出
- 每个 agent 在真实 PTY 终端保持独立 TUI（基于 libghostty-vt）
- runnerd 后台服务使 agent 会话在应用关闭后持续运行
- runner CLI 可启动聊天、运行 crew、跟踪 mission

## 适用场景

- 让 coder 与 reviewer 两个 agent 在同一任务中分工协作
- 从手机远程查看和操控电脑上运行的 agent 会话
- 集中管理多个 agent 的 MCP 服务器与技能配置

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Claude Code, Codex, Antigravity CLI and pi on the same task, in one mission. Each agent keeps its own TUI in a rea
> L43: Runner brings CLI coding agents together in reusable crews, with real terminals and a shared mission feed. Your ses
> L92: **First-tier:** Claude Code, Codex, Antigravity CLI and pi. These four runtimes are Runner's first-class citizens —

## 星数曲线

```mermaid
xychart-beta
    title "yicheng47/runner 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 504 --> 626
    line [514, 515, 518, 519, 521, 527, 537, 541, 543, 546, 548, 551, 561, 574, 580, 583, 586, 591, 592, 596, 600, 601, 600, 602, 616, 616]
```

2026-11-12 514 → 2026-12-11 616（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e27f18840a89` · [字段定义](../../DATASET.md)*
