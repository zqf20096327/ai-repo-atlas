# grinev/opencode-telegram-bot

⭐ 1,408 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/grinev/opencode-telegram-bot) · 个人维护

**OpenCode 的 Telegram 移动客户端：手机远程运行与监控本地 AI 编码任务**

运行于本机的 Telegram bot，作为 OpenCode CLI 的远程客户端：从手机发送提示、接收含代码文件的结果，支持会话/项目/worktree 管理、实时状态与子代理进度展示、模型切换、Plan/Build 模式、定时任务与消息队列，语音消息经 Whisper 兼容 API 转写后作为提示发送。通信仅经本地 OpenCode API 与 Telegram Bot API，不开放端口，带用户 ID 白名单。需 Node.js 22.14+ 与本机运行的 OpenCode，V1/V2 均支持，UI 多语言本地化。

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

- 通过 Telegram 远程发送提示并接收代码文件结果，不开放端口
- 会话/项目/worktree 管理、模型切换、Plan/Build 模式、子代理进度
- 语音消息经 Whisper 兼容 API 转写为提示，支持定时任务与消息队列
- 用户 ID 白名单与多语言本地化（14 种语言）

## 适用场景

- 离开电脑时用手机向本地 OpenCode 发起并跟进编码任务
- 通过 Telegram 审批代理的提问与权限请求
- 为耗时编码任务设置定时或周期执行并接收通知

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: OpenCode Telegram Bot is a secure Telegram client for OpenCode CLI that runs on your local machine.
> L13: Run AI coding tasks, monitor progress, switch models, and manage sessions from your phone.

## 星数曲线

```mermaid
xychart-beta
    title "grinev/opencode-telegram-bot 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1367 --> 1412
    line [1370, 1371, 1370, 1373, 1375, 1379, 1381, 1382, 1384, 1386, 1389, 1391, 1392, 1394, 1396, 1399, 1400, 1404, 1405, 1407, 1409, 1409]
```

2026-11-20 1,370 → 2026-12-19 1,409（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0674125ff043` · [字段定义](../../DATASET.md)*
