# EvannZhongg/Nosis

⭐ 129 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/EvannZhongg/Nosis) · 个人维护 · 中文 README

**本地优先的个人 agent 应用：TUI/GUI/飞书三端接入**

本地优先的个人 agent 应用，围绕 agent_core 与 agent_runtime 两层组成：提供本地工作区操作、会话持久化、上下文管理、长期记忆、计划、子 agent、定时任务与 Skill/Plugin/MCP 扩展。通过 Bridge 进程对接三种前端：终端 TUI、浏览器 GUI 和飞书消息。会话按三种权限预设控制 shell 执行，shell 进入沙箱或宿主环境，文件工具限制在工作区内。数据以 JSONL 日志和普通文件形式存于 ~/.nosis/。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话级权限预设（Ask for approval / Workspace Access / Full Access）与 OS 沙箱 shell 执行
- 桌面自动化：截图、启动应用、控制鼠标键盘
- 全局与工作区范围的长期记忆及 one-shot/interval/cron 定时任务
- TUI、GUI、飞书共享同一 Session Host 与 Bridge 协议

## 适用场景

- 在终端或浏览器中运行带审批控制的个人 agent
- 通过飞书消息远程驱动 agent 并审批操作
- 让 agent 执行桌面自动化与定时任务

## 场景标签

`AI 助手` `Agent 记忆` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L15: - `agent_core` provides frontend-agnostic agent mechanisms.
> L16: - `agent_runtime` reads application configuration and assembles the Core into a runnable instance.
> L22: - **Controlled local execution**: A session supports three permission presets — `Ask for approval`, `Workspace Acce

## 星数曲线

```mermaid
xychart-beta
    title "EvannZhongg/Nosis 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-19"]
    y-axis "stars" 16 --> 139
    line [104, 83, 26, 58, 97, 120, 125, 126, 129, 129]
```

2026-11-20 104 → 2026-12-19 129（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8d67526adeb3` · [字段定义](../../DATASET.md)*
