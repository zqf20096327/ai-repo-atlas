# leeguooooo/shikigami

⭐ 37 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/leeguooooo/shikigami) · [官网](https://shikigami.leeguoo.com) · 个人维护 · 中文 README

**飞书/Lark 个人 AI 代答与编码任务交接助手**

运行在用户本人账号上的个人 AI 助手：用户离开时代管 Lark/微信等聊天回复，返回后无缝接管。任务侧在后台运行编码任务（经 Codex、Claude Code 等已有 AI 工具执行），支持 runs/attend/background 等交接命令与 Rex 控制台查看。本体不带模型，回复与代码由用户已配置的 AI 工具生成；本地 SQLite 记录事件与审批，支持 shadow mode 试运行、随时暂停接管、五分钟静默让位与自动升级。面向需要随时在线的 Lark/飞书重度个人用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以本人账号代答，无需向群内添加机器人
- 任务后台运行与会话交接（Rex 控制台支持暂停/继续/分离/取消）
- 覆盖 Lark、微信、钉钉、Slack、Telegram 等多平台适配器
- 自身不带模型，复用用户已有的 Codex/Claude Code 等 AI 工具

## 适用场景

- 开会或夜间时段让 AI 代答飞书/工作群消息
- 下班前把编码排查任务留在后台，回来查看结果并继续
- 为调试协作一键创建飞书群并邀请相关人员

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5:  Covers for you whenever something comes up. It works from your own accounts and picks up what you were doing. Say a
> L29: - **Light to run.** One program on your own computer. It brings no model: replies and code are written by the AI to
> L87: - **Platforms handle conversation.** Each one is an adapter over the platform's own CLI, signed in as you: lark-cli
> L88: - **Shikigami tracks the handoff.** Local SQLite records events, approvals, runs, outgoing messages and audit histo

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/shikigami 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 38
    line [23, 25, 37]
```

2026-12-30 23 → 2027-01-01 37（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fa59a9a41b37` · [字段定义](../../DATASET.md)*
