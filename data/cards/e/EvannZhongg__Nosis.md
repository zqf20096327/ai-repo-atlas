# EvannZhongg/Nosis

⭐ 129 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/EvannZhongg/Nosis) · 个人维护 · 中文 README

**本地优先的个人 agent 应用：桌面/TUI/飞书三端访问**

开源轻量的个人 agent 应用，agent_core 提供与前端无关的 agent 机制，经 Bridge 供 TUI、GUI 与飞书三种前端访问。支持每会话权限预设（审批/工作区/完全访问）、OS 沙箱 shell 执行、桌面自动化（截图与点击/拖拽/输入）、网页抓取与搜索、长期记忆、一次性/定时/cron 任务、子代理与 Skill/Plugin/MCP 扩展。会话、计划与记忆以纯文件持久化在 ~/.nosis/ 下。需 Python≥3.11、Node.js≥22、uv，源码安装另需 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三端前端（TUI/GUI/飞书）共享同一 Session Host 与 Bridge 协议
- 每会话权限预设与 OS 沙箱 shell 执行，Linux 用 bubblewrap
- 桌面自动化工具 computer_screenshot/computer_action
- 会话以 append-only JSONL 日志持久化，可恢复

## 适用场景

- 在终端用 TUI 驱动本地工作区的 agent 任务
- 让 agent 观察并操作桌面完成自动化操作
- 通过飞书与个人 agent 交互并审批其操作
- 配置定时任务与长期记忆做个人助理

## 场景标签

`AI 助手` `Agent 记忆` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: Nosis is an open-source, lightweight personal agent application. It provides local workspace operations, human appro
> L22: - **Controlled local execution**: A session supports three permission presets — `Ask for approval`, `Workspace Acce
> L28: - **Models and media**: OpenAI-compatible endpoints use the native OpenAI SDK; other routes and image generation us

## 星数曲线

```mermaid
xychart-beta
    title "EvannZhongg/Nosis 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-18"]
    y-axis "stars" 16 --> 139
    line [104, 83, 26, 58, 97, 120, 125, 126, 129, 129]
```

2026-11-19 104 → 2026-12-18 129（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `337194b5c5ca` · [字段定义](../../DATASET.md)*
