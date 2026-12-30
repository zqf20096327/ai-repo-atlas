# smixs/agent-second-brain

⭐ 548 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/smixs/agent-second-brain) · [官网](https://t.me/aimastersme) · 个人维护

**常驻 Telegram 语音助手：把语音/消息整理进 Obsidian 知识库**

面向个人用户的第二大脑系统：通过 Telegram 发送语音、文字、照片与文档，运行在自有 VPS 上的 bot 驱动一个长驻的交互式 Claude Code 会话（tmux），将内容分类为带类型和 wiki 链接的 markdown 卡片写入用户自己的 Obsidian vault。内置 autograph 记忆引擎，实现 Ebbinghaus 遗忘曲线、五层级衰减与 MOC 索引。语音经 Deepgram 转录，文本经 Claude 订阅处理，vault 数据留在本机。以 bootstrap 脚本一键安装到 Ubuntu VPS，配置 systemd 服务常驻运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音/文字/文件经 Telegram 捕获并自动写入 Obsidian vault
- autograph 记忆引擎：类型化卡片、Ebbinghaus 五层衰减、MOC 索引、健康评分
- 单一长驻交互式 Claude Code 会话运行于订阅额度，CI 禁止 headless 调用
- watchdog 自愈与每日 🟢/🔴 健康报告，代理可从自然语言自建 cron 任务

## 适用场景

- 走路时随手发语音，晚上自动整理成知识卡片
- 随时向 bot 询问过去记录的内容并获得带链接引用的回答
- 让代理定时提醒、整理收件箱并生成每日报告

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L6: Voice note in Telegram → typed, linked knowledge in your Obsidian vault.
> L104: Telegram ──▶ bot (aiogram) ──▶ persistent Claude Code session (tmux pane)
> L76:  🎙 Total capture Voice (Deepgram, seconds), text, photos, documents, videos, forwarded posts, whole albums — the ag

## 星数曲线

```mermaid
xychart-beta
    title "smixs/agent-second-brain 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 510 --> 551
    line [513, 515, 516, 517, 518, 521, 522, 524, 526, 527, 528, 529, 536, 541, 542, 543, 544, 545, 546, 548]
```

2026-12-01 513 → 2026-12-30 548（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-23 · 置信度 high · 依据 README sha `db391ac97444` · [字段定义](../../DATASET.md)*
