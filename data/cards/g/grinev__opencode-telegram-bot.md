# grinev/opencode-telegram-bot

⭐ 1,382 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/grinev/opencode-telegram-bot) · 个人维护

**Telegram 手机客户端：远程运行与监控本地 OpenCode AI 编码任务**

运行在本机的 OpenCode CLI Telegram 客户端（Node.js/TypeScript）：从手机发送编码任务、查看实时状态、切换模型、管理会话与 git worktree，支持子代理进度、定时任务、消息队列、语音转写（Whisper 兼容 API）、文件与图片收发。安全机制为用户 ID 白名单，不开放端口。前置依赖 Node.js 22.14+ 与本机 OpenCode 服务端，支持 V1/V2，提供 npx 直运行、npm 全局安装与 Docker 部署，UI 多语言。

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

- 远程发送提示词并接收带代码文件的完整结果，会话/项目/工作树管理与搜索
- 实时状态钉消息：模型、上下文用量、变更文件；支持 Plan/Build 模式切换
- 语音消息经 Whisper 兼容 API 转写为提示词；支持图片、PDF 附件与定时任务
- 用户 ID 白名单，仅与本地 OpenCode 服务和 Telegram Bot API 通信

## 适用场景

- 在手机上远程向本地 OpenCode 发起并跟进编码任务
- 离开电脑时通过 Telegram 回答代理提问、批准权限
- 定时或批量排队执行编码任务并查看会话成本

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L11: OpenCode Telegram Bot is a secure Telegram client for OpenCode CLI that runs on your local machine.
> L13: Run AI coding tasks, monitor progress, switch models, and manage sessions from your phone.
> L30: - **OpenCode V2 support** — works with the new OpenCode V2 as well as the classic V1; for setup details, see Old an

## 星数曲线

```mermaid
xychart-beta
    title "grinev/opencode-telegram-bot 星数(近 26 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 1272 --> 1392
    line [1290, 1291, 1294, 1296, 1306, 1319, 1325, 1282, 1345, 1349, 1351, 1353, 1355, 1356, 1359, 1363, 1365, 1368, 1370, 1371, 1370, 1373, 1375, 1379, 1381, 1382]
```

2026-10-27 1,290 → 2026-11-29 1,382（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5f817b5f4c58` · [字段定义](../../DATASET.md)*
