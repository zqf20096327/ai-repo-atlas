# praxeic/sulla-desktop

⭐ 15 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/praxeic/sulla-desktop) · [官网](https://sulladesktop.com) · 组织维护

**给企业和个人用户的本地 AI 执行助理，用自然语言构建自动化工作流**

基于 Electron 与 Lima VM 的桌面 AI 助理应用。用户用自然语言描述任务，应用将其转化为可视化工作流，支持定时、日历、聊天等触发方式，通过内置 Chromium 浏览器与 300+ 集成执行操作。工作流状态检查点存至 Postgres 以支持断点恢复；凭证以 AES-256 加密存储；agent 在隔离虚拟机内运行。需外接 AI 提供商账号或 API key。支持 macOS 11+/Windows 10+/Ubuntu 20.04+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述任务并生成可编辑的可视化工作流（YAML 存储）
- 内置 Chromium 浏览器，可操作无 API 的网站；300+ 应用集成
- 工作流每步检查点保存，运行状态存 Postgres，支持断点恢复
- 沙箱虚拟机执行、AES-256 凭证加密与审批步骤机制

## 适用场景

- 每周自动跟进逾期发票并发送提醒邮件
- 自动整理收件箱并起草常规回复
- 将每周笔记转为博客草稿和社交媒体内容供审核

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Sulla is an AI executive assistant that lives on your computer.
> L119: - **Workflow engine.** Workflows are graphs of typed nodes: triggers (schedule, calendar, chat, heartbeat, desktop

## 星数曲线

```mermaid
xychart-beta
    title "praxeic/sulla-desktop 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-30 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e5736a49cdd8` · [字段定义](../../DATASET.md)*
