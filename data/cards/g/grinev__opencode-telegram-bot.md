# grinev/opencode-telegram-bot

⭐ 1,416 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/grinev/opencode-telegram-bot) · [官网](https://opencode-telegram.github.io/) · 个人维护

**通过 Telegram 手机端远程运行和监控本地 OpenCode 编码任务**

运行在本机的 OpenCode CLI Telegram 客户端：从手机发送编码任务提示、实时查看进度与子代理活动、切换模型与 Plan/Build 模式、管理会话与 git worktree、处理文件附件与语音转写（Whisper 兼容 API）。通过 Telegram Bot API 与本地 OpenCode API 通信，不开放端口。提供 Node.js 22.14+ 环境下的 npx/npm 全局安装、daemon 模式、systemd 文档与 Docker 部署，支持 16 种界面语言与用户 ID 白名单。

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

- 远程发送任务并实时跟踪会话、上下文用量、成本与变更文件
- 语音消息经 Whisper 兼容 API 转写为提示词
- 消息队列/Steer、定时任务、子代理活动与交互式问答审批
- 支持 OpenCode V1/V2、MCP 服务器管理与自定义命令/技能目录

## 适用场景

- 通勤时用手机给本机 OpenCode 派发并监控编码任务
- 通过 Telegram 审批代理的权限请求和提问
- 定时或重复执行提示词任务

## 场景标签

`编码 Agent` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L11: OpenCode Telegram Bot is a secure Telegram client for OpenCode CLI that runs on your local machine.
> L13: Run AI coding tasks, monitor progress, switch models, and manage sessions from your phone.
> L30: - **OpenCode V2 support** — works with the new OpenCode V2 as well as the classic V1; for setup details, see Old an

## 星数曲线

```mermaid
xychart-beta
    title "grinev/opencode-telegram-bot 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1383 --> 1419
    line [1386, 1389, 1391, 1392, 1394, 1396, 1399, 1400, 1404, 1405, 1407, 1409, 1408, 1407, 1408, 1407, 1409, 1410, 1411, 1414, 1416, 1416]
```

2026-12-03 1,386 → 2027-01-02 1,416（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d273f69f39a3` · [字段定义](../../DATASET.md)*
