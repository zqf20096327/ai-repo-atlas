# grinev/opencode-telegram-bot

⭐ 1,407 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/grinev/opencode-telegram-bot) · 个人维护

**OpenCode 的 Telegram 移动客户端：手机上运行并监控本地 AI 编码任务**

运行在本地机器上的 Telegram Bot，作为 OpenCode CLI 的远程客户端：用户从手机发送提示词、查看实时状态、切换模型、管理会话与 git worktree、审批权限交互、转录语音消息并通过 Whisper 兼容 API 提交。支持 OpenCode V1/V2，提供用户 ID 白名单、定时任务、消息队列与文件收发。安装方式为 npx 直接运行或 npm 全局安装，亦提供 Docker 容器部署（OpenCode 留在宿主机）。不开放端口，仅连接本地 OpenCode 服务与 Telegram Bot API。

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

- 远程发送编码任务并以文件形式接收完整结果
- 实时状态：项目/worktree、模型、上下文用量与变更文件列表
- 语音消息转录（Whisper 兼容 API）与交互式权限审批按钮
- 定时任务、消息队列与多语言界面（含简体中文）

## 适用场景

- 离开电脑时用手机监控和推进 AI 编码任务
- 远程回答 agent 提问并批准权限请求
- 管理多个 OpenCode 项目、会话与 worktree 的切换

## 场景标签

`编码 Agent` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L11: OpenCode Telegram Bot is a secure Telegram client for OpenCode CLI that runs on your local machine.
> L13: Run AI coding tasks, monitor progress, switch models, and manage sessions from your phone.
> L36: - **Model switching** — pick models from OpenCode favorites and recent history directly in the chat (favorites are 

## 星数曲线

```mermaid
xychart-beta
    title "grinev/opencode-telegram-bot 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1370 --> 1412
    line [1373, 1375, 1379, 1381, 1382, 1384, 1386, 1389, 1391, 1392, 1394, 1396, 1399, 1400, 1404, 1405, 1407, 1409, 1408, 1407, 1408, 1407]
```

2026-11-25 1,373 → 2026-12-24 1,407（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bd070ab5c26c` · [字段定义](../../DATASET.md)*
