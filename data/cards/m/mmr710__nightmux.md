# mmr710/nightmux

⭐ 28 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/mmr710/nightmux) · [官网](https://mmr710.github.io/nightmux/) · 个人维护

**夜间无人值守编排多个 AI 编程 agent 的自托管工具**

基于 tmux 的 AI 编程 agent 编排器：夜间依次驱动 Claude Code、Codex、Gemini 等终端 agent，一个 agent 用量耗尽或退出后生成 HANDOFF.md 交接给下一个，用 --until 指定的测试命令作为完成门禁（失败输出回灌为下一轮提示，最多 20 轮）。单文件 Python 标准库实现，零第三方依赖，无 API key。可选 daemon 提供 Telegram/Discord/Slack 聊天控制、看板、用量报告、预算上限与 rootless Docker 沙箱。Windows 不原生支持（需 tmux）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用量耗尽时自动 failover，交接文件含任务、git status 与 diffstat
- --until 测试门禁：失败输出直接回灌为下一轮提示
- wrapped 子命令读取本地转录按公开 API 价目估算 30 天 token 花费
- 支持 9 个终端 agent，分 full/partial/basic 三级，由 CI 漂移守卫验证

## 适用场景

- 夜间让 agent 循环修测试直到通过，额度用完自动换下一个
- 在手机上通过 Telegram 批准权限请求、管理多项目夜间队列
- 统计本月各 agent 实际消耗的 token 与估算成本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Run Claude Code, Codex and Gemini overnight. When one hits its usage limit, the next takes over — until your tests
> L85: Any terminal coding agent works: nightmux types into its `tmux` pane and reads the screen back.
> L19: - **Nothing to set up.** One Python stdlib file over `tmux` and your existing agent CLIs. No bot, no API keys, no r

## 星数曲线

```mermaid
xychart-beta
    title "mmr710/nightmux 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-23 28 → 2026-12-22 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `08f2408c256f` · [字段定义](../../DATASET.md)*
