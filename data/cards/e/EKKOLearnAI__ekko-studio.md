# EKKOLearnAI/ekko-studio

⭐ 12,139 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/EKKOLearnAI/ekko-studio) · [官网](https://ekkostudio.xyz) · 组织维护 · 中文 README

**本地优先的多 Agent 聊天、编码与可视化工作台**

在本地运行 Ekko/Hermes/Claude Code/Codex 等 Agent 的工作台：提供单聊、群聊与可视化工作流三种方式组织 Agent 步骤，带文件浏览器、终端、桌面 Agent 浏览器、定时任务、看板与用量统计；通过 10 个平台通道（Telegram/Discord/微信/飞书/QQ 等）接入消息。桌面端支持 Windows/macOS/Linux，可 npm 或 Docker 自托管，配 iOS/Android 伴随应用。编码类 Agent 的 CLI 需安装在后端所在机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单聊、群聊、工作流共享同一 Agent 目录，支持 Socket.IO 流式响应
- Vue Flow 可视化工作流：条件分支、循环、审批门、运行历史与回放
- 统一配置 10 个平台通道（Telegram/Discord/微信/飞书/QQ 等）
- 凭据池自动发现模型，支持 OpenAI 兼容 provider 与 OAuth 设备流

## 适用场景

- 在一台机器上集中管理多个编码 Agent 的会话与输出
- 把多个 Agent 拉进群聊并按 @mention 触发回复
- 用可视化工作流编排多步骤 Agent 任务并加审批门
- 通过手机 App 远程跟进桌面端 Agent 任务进度

## 场景标签

`多智能体` `编码 Agent` `聊天机器人` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Run Ekko Agent, Hermes Agent, Claude Code, and Codex on your own machine.
> L43: |Multi-agent runtime|Connects the agents listed below with streaming responses, tool traces, generated-file preview
> L46: |Automation|Builds executable visual workflows and connects the supported runtimes through schedules, approval gate

## 星数曲线

```mermaid
xychart-beta
    title "EKKOLearnAI/ekko-studio 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 11797 --> 12170
    line [11828, 11833, 11834, 11844, 11846, 11851, 11855, 11858, 11864, 11869, 11916, 11950, 11961, 11977, 11991, 12006, 12012, 12027, 12031, 12039, 12045, 12065, 12066, 12110, 12132, 12139]
```

2026-11-27 11,828 → 2026-12-26 12,139（+311）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `488484f6e4dd` · [字段定义](../../DATASET.md)*
