# smixs/pi-durable-telegram

⭐ 69 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/smixs/pi-durable-telegram) · [官网](https://github.com/smixs/pi-durable-telegram#readme) · 个人维护 · 中文 README

**在服务器上常驻运行的 pi agent，通过 Telegram 与之对话**

基于开源编码 agent pi 与 pi-durable 持久化引擎的 Telegram 网关：对话、队列与任务检查点存入 SQLite，进程崩溃或服务器重启后在有限重试策略内恢复中断的模型请求。用户在 Telegram 中发文本、照片、PDF、语音，服务器上的 agent 调用工具后回帖，无需开放公网端口；支持话题分隔、消息队列、/new //stop //compact //status 等命令及可开关的搜索、MCP、技能、后台 helpers、定时任务、审批等插件。需 Linux 服务器与 AI 订阅或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化执行：崩溃/重启后按有限重试策略恢复中断的模型请求
- Telegram 即入口：文本/图片/语音/文件交互，无需域名或 Web 服务器
- 话题（Threaded Mode）各自独立历史与队列，互不阻塞
- 插件机制：Web 搜索、MCP、Skills、Helpers、任务提醒、审批按钮

## 适用场景

- 在手机上随时让服务器上的 agent 排查站点故障或磁盘占用
- 服务器重启后回到对话仍能拿到此前任务的答案
- 用话题并行推进多个长任务
- 给 agent 配置定时任务与风险步骤审批

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: **Your own AI agent that lives on your server and answers you in Telegram.**
> L17: Built on pi, an open-source coding agent, and its new durable engine
> L20: **How it differs from plain pi.** When plain pi dies, you restart it, find the session and say "continue". pi-durab

## 星数曲线

```mermaid
xychart-beta
    title "smixs/pi-durable-telegram 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-23"]
    y-axis "stars" 50 --> 70
    line [51, 53, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 68, 69]
```

2026-11-24 51 → 2026-12-23 69（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e459897320af` · [字段定义](../../DATASET.md)*
