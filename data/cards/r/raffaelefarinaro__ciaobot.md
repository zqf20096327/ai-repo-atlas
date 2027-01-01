# raffaelefarinaro/ciaobot

⭐ 13 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/raffaelefarinaro/ciaobot) · [官网](https://www.raffaelefarinaro.com/ciaobot/) · 个人维护

**为 Claude Code/OpenCode 等 agent 提供持久工作区的个人助手**

Ciaobot 是围绕已有 agent CLI（Claude Code、Codex、Antigravity CLI、OpenCode）构建的持久个人工作区：按 workspace→project→chat 组织工作，提供持久记忆、Markdown 笔记、文档附件、定时任务与可复核的记忆入库流程（记忆变更进 Git 历史，可回滚）。它本身不托管模型，登录与模型选择来自本机已安装的 agent CLI；macOS 提供 DMG 应用，Linux 通过安装脚本以 uv 部署并运行 systemd 服务，另有 iPhone/iPad 客户端与浏览器访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 agent 对话提供项目上下文、持久记忆与可复核的记忆队列
- 笔记为自有 Markdown 文件，工作区带私有 Git 备份与历史回滚
- 项目可关联 Git 仓库进入 code mode，读取 AGENTS.md 与技能
- Artifacts 仪表盘支持定时刷新（如每周一 08:00 更新）

## 适用场景

- 让 Claude Code/OpenCode 的对话积累并记住项目背景
- 每周自动跑重复任务并留下可检查的结果
- 把 agent 产出整理为可审阅、可回滚的 Markdown 知识库
- 通过手机浏览器或 App 远程访问本机 agent

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5: Ciaobot is your **second brain and personal assistant**: a persistent personal workspace for the agents you already 
> L7: **Your agents do the work. Ciaobot remembers.** The agents handle models and tools; Ciaobot adds projects, durable m
> L33: Ciaobot drives the agent CLI installed on the computer running Ciaobot. Your login and model choices come from that

## 星数曲线

```mermaid
xychart-beta
    title "raffaelefarinaro/ciaobot 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-28", "2027-01-01"]
    y-axis "stars" 10 --> 14
    line [11, 12, 11, 12, 13, 13]
```

2026-12-03 11 → 2027-01-01 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1dcf045e80d4` · [字段定义](../../DATASET.md)*
