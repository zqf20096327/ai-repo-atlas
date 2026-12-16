# grinev/opencode-telegram-bot

⭐ 1,407 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/grinev/opencode-telegram-bot) · 个人维护

**Telegram 远程客户端：手机上运行和监控本地 OpenCode 编码任务**

面向 OpenCode CLI 的 Telegram 客户端，运行在用户本地机器上，仅与本地 OpenCode 服务器和 Telegram Bot API 通信，不开放端口。提供会话管理、模型切换、Plan/Build 模式切换、实时状态与子代理进度展示、语音消息转写（Whisper 兼容 API）、文件收发、定时任务、消息队列、git worktree 切换和用户 ID 白名单安全机制。支持 OpenCode V1/V2，通过 npx 或 npm 全局安装运行，另有 Docker 部署与 systemd 配置文档。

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

- 远程发送提示并接收完整结果，代码以文件形式回传
- 会话/项目/工作树管理与按标题或 ID 搜索
- 语音消息经 Whisper 兼容 API 转写为提示词
- 严格用户 ID 白名单，无开放端口与暴露 API

## 适用场景

- 离开电脑时用手机向本地编码代理下发任务
- 远程跟踪 OpenCode 会话进度并审批代理提问
- 定时或周期性运行编码提示任务

## 场景标签

`编码 Agent` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L11: OpenCode Telegram Bot is a secure Telegram client for OpenCode CLI that runs on your local machine.
> L13: Run AI coding tasks, monitor progress, switch models, and manage sessions from your phone.
> L30: - **OpenCode V2 support** — works with the new OpenCode V2 as well as the classic V1; for setup details, see Old an

## 星数曲线

```mermaid
xychart-beta
    title "grinev/opencode-telegram-bot 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1359 --> 1409
    line [1363, 1365, 1368, 1370, 1371, 1370, 1373, 1375, 1379, 1381, 1382, 1384, 1386, 1389, 1391, 1392, 1394, 1396, 1399, 1400, 1404, 1405, 1405]
```

2026-11-17 1,363 → 2026-12-16 1,405（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `45702c503098` · [字段定义](../../DATASET.md)*
