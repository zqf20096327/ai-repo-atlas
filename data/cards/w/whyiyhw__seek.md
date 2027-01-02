# whyiyhw/seek

⭐ 25 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/whyiyhw/seek) · [官网](https://seek.whyiyhw.com) · 个人维护 · 中文 README

**单二进制本地编码 agent 引擎：脚本/编辑器驱动的自动化代码任务**

seek 是一个约 6 MB 的静态 Go 二进制编码 agent 引擎，无守护进程、无 Python/Node 运行时、无遥测。两种驱动方式：脚本/CI 用 `seek --json -p` 逐行输出 JSON 事件，编辑器/调度器用 `seek acp` 走 ACP 协议。内置 plan mode、子 agent、cron 定时任务、记忆、MCP、goal/autopilot 长任务、代码评审与 webhooks。权限分级控制 shell/文件/git push，沙箱默认关闭（Windows 无沙箱）。围绕 DeepSeek 缓存定价设计，实测 95–97% 缓存命中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Go 二进制，JSONL 事件流或 ACP 协议两种驱动接口
- goal run / autopilot 将目标拆解为并行 git worktree 任务并本地提交
- 缓存友好的上下文管理（工具定义不变、输出裁剪、95–97% 缓存命中）
- 分级权限模型与可选沙箱（macOS Seatbelt、Linux Landlock）

## 适用场景

- 在 CI 脚本中无人值守地修复失败的测试并解析退出码与事件流
- 在 Zed 等编辑器中通过 ACP 接入编码 agent
- 用 cron 定时执行代码维护任务
- 按 rubric 对 JSONL 批次打分评审（seek judge）

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  A headless coding agent engine. Start it from a script, a CI job, an editor or a dispatcher. It works in your repo 
> L13: There are two ways to drive it:
> L63: Event types are a stable contract, listed in `docs/guide-commands.md`.

## 星数曲线

```mermaid
xychart-beta
    title "whyiyhw/seek 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-04 24 → 2027-01-02 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `94b35101b9f1` · [字段定义](../../DATASET.md)*
