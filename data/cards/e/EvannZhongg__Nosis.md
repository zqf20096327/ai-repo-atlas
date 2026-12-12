# EvannZhongg/Nosis

⭐ 129 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/EvannZhongg/Nosis) · 个人维护 · 中文 README

**本地优先的个人 agent 运行时：多前端接入+沙箱执行**

开源轻量级个人 agent 应用：单一 agent core 通过 Bridge 连接 TUI、浏览器 GUI 与飞书三种前端。提供会话级权限预设（询问批准/工作区/完全访问）、OS 沙箱 shell 执行、桌面截图与操作工具、长期记忆、计划、子 agent、一次性/间隔/cron 定时任务，以及 Skill/Plugin/MCP 扩展。会话、计划与记忆以纯文件持久化在 ~/.nosis/。安装需 Python>=3.11、Node.js>=22、uv，源码安装还需 Rust；Linux 沙箱依赖 bubblewrap，Windows shell 需 PowerShell 7。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三前端（TUI/GUI/飞书）通过 Bridge 共享会话状态与执行语义
- 三级权限预设与 OS 沙箱 shell 执行（bubblewrap/sandbox-exec）
- 桌面自动化工具 computer_screenshot/computer_action，按权限预设确认
- Skill/Plugin/MCP 扩展系统，模型路由按角色独立配置

## 适用场景

- 在终端或本地 GUI 中运行带人工批准的 agent 任务
- 通过飞书消息远程驱动本地 agent 并审批操作
- 给 agent 配置定时任务与长期记忆做日常自动化

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Nosis is an open-source, lightweight personal agent application. It provides local workspace operations, human appro
> L22: - **Controlled local execution**: A session supports three permission presets — `Ask for approval`, `Workspace Acce
> L34: Requirements: Python >= 3.11, Node.js >= 22, uv, and Rust stable when installing from source. Linux workspace execu

## 星数曲线

```mermaid
xychart-beta
    title "EvannZhongg/Nosis 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-12"]
    y-axis "stars" 16 --> 139
    line [103, 104, 83, 26, 58, 97, 120, 125, 126, 129, 129]
```

2026-11-13 103 → 2026-12-12 129（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c42d3d07142c` · [字段定义](../../DATASET.md)*
