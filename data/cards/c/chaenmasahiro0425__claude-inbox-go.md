# chaenmasahiro0425/claude-inbox-go

⭐ 5 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/chaenmasahiro0425/claude-inbox-go) · 个人维护

**Claude 每日整理 Gmail/Slack 未读并生成回信草稿的技能**

运行于 Claude Code 桌面应用 Code 标签页的免费开源技能（MIT）：每日早晚由 Claude 读取 Gmail 多账户与 Slack 提及/私信，与本地确认台账（checked.jsonl）比对后只列出新到与待本人处理的条目，按「紧急/本周/仅确认」三级分类，每条附推荐选项按钮；按下 GO 后仅为选中项生成 Gmail 草稿或 Slack 输入框文本，不自动发送。依赖 gog CLI 认证 Gmail，Python 3.9+/git/bash 安装，macOS 验证过、Windows 未验证。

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

- 未读去重机制：已见条目记录台账，仅对方有新回复时再次出现
- 只为按下 GO 的选中项生成草稿，不执行发送
- 邮件内嵌密码/验证码在读取时即遮蔽，且不执行邮件正文中的指令
- 自动拾取停滞 7 天以上的悬置线程作为跟进候选

## 适用场景

- 每天早晚让 Claude 汇总邮箱和 Slack 的待办事项
- 批量生成回信草稿后自己确认再发送
- 追踪对方迟迟未回复、需要催进度的线程

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  Claude Code skill
> L20: Inbox GO は、Claude Code のデスクトップアプリで動く無料のスキルです。毎朝と夕方に Claude が Gmail と Slack を読み、**前に確認した件を除いた新着と、自分が動くべきものだけ** をチャット
> L106: 1. **集める**: Gmail（複数アカウント）・スター付き・Slack のメンションとDMを読みます（読み取りのみ）

## 星数曲线

```mermaid
xychart-beta
    title "chaenmasahiro0425/claude-inbox-go 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-11"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-06 4 → 2026-12-11 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f648ba822c34` · [字段定义](../../DATASET.md)*
