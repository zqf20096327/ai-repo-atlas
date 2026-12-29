# istota-project/istota

⭐ 15 · Python · EUPL-1.2 · 推送 2026-12-27 · [GitHub](https://github.com/istota-project/istota) · [官网](https://istota.cynium.com) · 个人维护

**自托管的个人操作系统：AI agent 管理你的记录与日常事务**

运行在自有服务器或 Mac 的 Linux VM 上的开源个人操作系统，将聊天、持久记忆、后台任务调度与网页模块（feeds、简报、健康、位置、记账）整合为一套系统。agent 通过受控工具集跨模块操作，运行时强制文件系统隔离（Bubblewrap）、网络代理白名单与凭据代理注入。数据存于 SQLite、Markdown、Beancount 等普通格式，无托管控制面。模型路径为 Claude Code CLI 或 OpenAI 兼容端点。要求专用 Debian 13 机器或 Apple silicon Mac；pre-1.0，配置与架构可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | EUPL-1.2 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 跨日历、邮件、文件、记忆等模块操作，工具集带文档化命令
- Bubblewrap 沙箱、网络代理白名单、凭据占位符注入三层隔离
- 记录与数据存于 SQLite/Markdown/Beancount 等普通格式，无云账户依赖
- SvelteKit 响应式 web UI，模块查看与编辑无需模型调用

## 适用场景

- 在自有服务器上搭建个人数据与 agent 一体的系统
- 把 feeds、日历、健康、账目整合为一个可查询的记录库
- 通过聊天或邮件/WhatsApp 让 agent 代办日常任务

## 场景标签

`AI 助手` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source personal operating system with an AI agent and a first-class web UI.
> L11: Istota runs on your own server or in a VM on your Mac. It combines chat, persistent memory, background jobs, and we
> L66: The applications hold your records, the scheduler runs background work, and the agent uses their tools under a shar
> L87: |Files and relics|A file browser with previews and editing, and relics: pages, dashboards, and small apps the agent

## 星数曲线

```mermaid
xychart-beta
    title "istota-project/istota 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ef8e66d2a07e` · [字段定义](../../DATASET.md)*
