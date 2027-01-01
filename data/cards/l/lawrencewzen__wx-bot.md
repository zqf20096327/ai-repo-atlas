# lawrencewzen/wx-bot

⭐ 270 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lawrencewzen/wx-bot) · 个人维护 · 中文 README

**把微信消息接入个人 AI Agent 的桥接工具**

wx-bot 通过腾讯官方 ClawBot / iLink 接口把微信消息接入本机，先落盘到本地 SQLite 收件箱再通过 webhook 推送或 pull 拉取交付给用户的 Agent，Agent 用 wx-bot send 命令回发微信。支持文本、图片、语音（带转写）、文件、视频，仅本人使用，只出不站监听 loopback。提供 install.sh 脚本安装、Docker（Pi Durable）、Cloudflare Workers 等部署方式，README 给出运维、故障排查与聊天记录归档配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 消息先落盘 SQLite 再确认，投递失败自动重投
- webhook 推送与 pull 领取（lease/ack 去重）两种投递方式
- 支持文本、图片、语音（带转写）、文件、视频收发
- 提供 status/doctor/health/requeue/update 等运维命令

## 适用场景

- 让 Grok、Muse 等 Agent 收发我的微信消息
- 个人微信接入自动化回复流程
- 在 Linux/macOS 本机部署只出站的微信消息管道

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14:  微信消息经腾讯官方 ClawBot / iLink 进入本机 <code>wx-bot</code>，
> L15:  落盘后推送给你的 Agent（webhook）或由 Agent 拉取（pull）；Agent 再用 <code>wx-bot send</code> 发回微信。
> L26: - **两种投递**：`webhook` 推给 Agent，`pull` 由 Agent 来取。

## 星数曲线

```mermaid
xychart-beta
    title "lawrencewzen/wx-bot 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 244 --> 272
    line [246, 249, 250, 251, 252, 253, 254, 256, 257, 259, 260, 261, 266, 268, 269, 270, 270]
```

2026-12-03 246 → 2027-01-01 270（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `18217af62477` · [字段定义](../../DATASET.md)*
