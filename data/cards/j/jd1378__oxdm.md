# jd1378/oxdm

⭐ 33 · Rust · AGPL-3.0 · 推送 2026-11-21 · [GitHub](https://github.com/jd1378/oxdm) · 个人维护

**支持 AI agent 调用的跨平台下载管理器**

面向 Linux/macOS/Windows 的下载管理器，用 Rust 编写，提供软件绘制 UI（无 GPU/工具包依赖）、定时队列（按时间表或未计费连接、接电、空闲等条件触发）、分段下载、断点续传与可配置重试。通过浏览器扩展（WebSocket 或原生消息）捕获下载，支持代理、凭据、校验和与速度限制等按任务设置。提供 `oxdm add/wait/resume` 等 CLI 命令，输出 JSON 与类型化退出码，专供脚本与 AI agent 驱动；附带 SKILL.md 格式的 Agent Skill 安装脚本与 Claude Code 插件渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 子命令（add/list/resume/wait）带 JSON 输出与稳定退出码，可被脚本与 AI agent 驱动
- 自动创建 Agent 分类与队列，agent 下载内容单独归档
- 附带 SKILL.md 开放标准的 Agent Skill，支持 Claude/Codex 等 agent 安装
- 浏览器扩展经 WebSocket 或原生消息捕获带 cookies/headers 的下载

## 适用场景

- 让 AI agent 通过命令行下载文件并集中管理
- 按条件（空闲/接电/非计费网络）定时批量下载
- 浏览器中捕获下载并自动续传失败任务

## 场景标签

 · 领域:下载/桌面工具

## 证据(README 行号)

> L24: - **Scriptable.** `oxdm add`, `oxdm wait`, `oxdm resume` and friends drive the running app from a terminal, a scrip
> L179: This repo ships an Agent Skill (the open
> L150: The `oxdm` binary also drives the running app. Whatever a script or an AI

## 星数曲线

```mermaid
xychart-beta
    title "jd1378/oxdm 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-19", "2026-12-21"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-12-10 31 → 2026-12-21 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `248c818c2032` · [字段定义](../../DATASET.md)*
