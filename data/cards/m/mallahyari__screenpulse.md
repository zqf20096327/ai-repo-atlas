# mallahyari/screenpulse

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/mallahyari/screenpulse) · 个人维护

**把 Mac 屏幕与编码 agent 状态经 Telegram 推送到手机的工具**

在本地 macOS 上运行的守护进程：通过 screencapture/Quartz 抓取整屏、窗口或裁剪区域，按间隔/cron 计划或按需发送到 Telegram，支持 HD PNG、内容未变跳过与日志停滞告警。同时为编码 agent（Claude Code、Codex、pi、shell 脚本）提供 notify/snap/ask-human 命令与 hook，使 agent 可汇报进度、提问并接收用户回复。提供本地 web 仪表盘、双向 Telegram bot 与 CLI；全部运行在本机，仪表盘仅监听 127.0.0.1。Agent 功能需另装 Claude Code 或 pi。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整屏/窗口/裁剪区域捕获，支持计划任务、--only-if-changed 与停滞告警
- ask-human：agent 向 Telegram 提问，用户按键或文字作答并回传 stdout
- 通过 hook 将 Telegram 消息送达正在运行的 Claude Code 会话，闲时会话以 fork 副本作答
- 本地 web 仪表盘（127.0.0.1）与 agent 友好的 CLI（支持 --json）

## 适用场景

- 长时训练/脚本运行时在手机上查看进度截图并接收停滞提醒
- 编码 agent 卡在权限确认或决策时一键作答
- 从 Telegram 向本机正在工作的 agent 会话发消息
- 定时监控某个终端窗口或日志区域的变化

## 场景标签

 · 领域:开发者工具/agent 运维监控

## 证据(README 行号)

> L7: Keep an eye on long-running work from your phone. ScreenPulse captures your Mac's screen, a window or a
> L12: You control it from a **local web dashboard**, a **two-way Telegram bot**, and an **agent-friendly CLI**
> L87: - Optional: Claude Code or pi, for the agent features

## 星数曲线

```mermaid
xychart-beta
    title "mallahyari/screenpulse 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-30 7 → 2027-01-02 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5dbf94cc9eaf` · [字段定义](../../DATASET.md)*
