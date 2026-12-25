# BrianArfi/ai-second-brain

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/BrianArfi/ai-second-brain) · 个人维护

**给 PM/管理者的个人 AI 工作台：生成晨会纪要、周报与待复草稿**

以 Claude Code 插件或源码工作区形式安装的开源 harness：读取用户的日历、Slack、邮件与会议记录，提供 /daily-update、/meeting-notes、/weekly-report、/follow-ups 等命令与 slash 流程，产出晨间计划、会议纪要、周报与待回复草稿；所有输出需用户批准后才会发出，修正可通过 /learn 保存为规则。本地 dashboard 运行于 localhost:3737，由 Python 标准库实现。运行依赖 Claude Code（付费 Claude 计划），另提供免终端的 ASB App 桌面应用及付费 Pro 功能（对话模式、手机同步等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从日历/Slack/邮件读取上下文，生成晨间简报、会议纪要与周报
- 所有发送/创建动作需用户审批，修正经 /learn 固化为规则
- 本地 dashboard（localhost:3737），纯 Python 标准库实现
- 以 Claude Code 插件（asb-core）或 git clone + install.sh 两种方式安装

## 适用场景

- 每周从多处会议记录汇总生成周报
- 自动整理会议纪要并标注行动项负责人
- 起草积压的回复并逐一审批发送

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L7: For PMs, team leads and founders whose week runs on meetings, Slack and Google Docs. Free and open source. This repo
> L17: **Use ASB Core (needs a terminal once).** The open-source harness in this repository. Everything runs inside your o
> L100: 3. **It reads your context and your tools, then drafts.** It pulls from what you connected: calendar, email, Slack

## 星数曲线

```mermaid
xychart-beta
    title "BrianArfi/ai-second-brain 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-24", "2026-12-25"]
    y-axis "stars" 30 --> 33
    line [32, 31, 32, 32]
```

2026-11-26 32 → 2026-12-25 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `273f0ba1842a` · [字段定义](../../DATASET.md)*
