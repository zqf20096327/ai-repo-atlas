# ericwang915/agent-hive

⭐ 33 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ericwang915/agent-hive) · [官网](https://ericwang915.github.io/agent-hive/) · 个人维护 · 中文 README

**把多个编程 agent CLI 组队调度的 macOS 应用**

Agent Hive 是一款开源 macOS 应用，把 Claude Code、Codex、Gemini CLI、Antigravity、DeepSeek Harness、Cursor Agent 等编程 agent CLI 同时运行并组织成团队：每个 agent 是一只'蜜蜂'，可单独对话、按时间表定时运行或由事件（提交、PR、评论、CI 失败）触发；可串成最多六只的接力链（一写一审）、由'Queen'主 agent 分派组任务。复用用户已有的 CLI 登录与订阅，本身不附带、不存储 API key。需 macOS 12+ 且 PATH 上至少有一个 agent CLI。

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

- 混合多 agent 团队：任意接受 prompt 的 CLI 均可接入
- 时间表调度与事件触发，含 Mac 睡眠补跑与每日预算上限
- Queen 主 agent 分派任务，接力链最多六只、审查回路最多三轮
- 夜间整理长期记忆与可复用技能，附带 honeycomb 可视化视图

## 适用场景

- 同时管理多个编程 agent 而不开一堆终端
- 定时或由 GitHub 事件自动触发 agent 运行
- 搭建'一个写、一个审、一个测'的接力工作流

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L29: Agent Hive is a macOS app that runs several coding-agent CLIs at once and lets them work as a team. Each agent is a
> L31: It uses the CLIs and logins you already have, including a Claude or ChatGPT subscription. It ships no API keys, sto
> L64: - At least one agent CLI on your `PATH`: `claude`, `codex`, `gemini`, `agy`, `dsh` or Cursor's `agent` (older insta

## 星数曲线

```mermaid
xychart-beta
    title "ericwang915/agent-hive 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 35
    line [4, 14, 21, 23, 27, 30, 31, 32, 33, 33]
```

2026-11-20 4 → 2026-12-19 33（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b3e0a99a4562` · [字段定义](../../DATASET.md)*
