# EvannZhongg/Nosis

⭐ 129 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/EvannZhongg/Nosis) · 个人维护 · 中文 README

**本地优先的个人 Agent 运行时，多前端访问带权限沙箱**

开源轻量的个人 Agent 应用，核心为 agent_core / agent_runtime / Bridge 三层架构：TUI、浏览器 GUI 与飞书消息三种前端通过 Bridge 协议驱动同一 Agent。提供会话级三级权限预设、OS 沙箱化的 shell 执行、桌面截图与操作自动化、计划与后台任务、长期记忆、子 Agent，以及 Skill / Plugin / MCP 扩展。会话以 JSONL 日志持久化为纯文件，可恢复。要求 Python ≥3.11、Node.js ≥22、uv，从源码安装还需 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级权限预设（Ask for approval / Workspace Access / Full Access）控制本地执行，shell 进沙箱
- desktop 截图与操作工具（computer_screenshot / computer_action）实现桌面自动化
- 会话以 append-only JSONL 日志持久化，可恢复；支持全局与工作区长期记忆及 cron 定时任务
- Skill / Plugin / MCP 扩展体系，第三方前端可通过 nosis-bridge stdio 协议或 TypeScript SDK 接入

## 适用场景

- 在终端或浏览器里运行一个有审批机制的个人 Agent 处理本地工作区任务
- 让 Agent 通过桌面操作自动化完成 GUI 软件中的流程
- 通过飞书在移动端与个人 Agent 会话并审批操作
- 用定时任务与长期记忆搭建可持续运转的个人助理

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a5d23447afd5` · [字段定义](../../DATASET.md)*
