# SPujol98/lazyhunt

⭐ 6 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/SPujol98/lazyhunt) · 个人维护

**自托管的求职助手：按你的真实经历打分职位并写求职信**

由浏览器扩展与 Python Telegram bot 组成的本地运行求职助手：扩展在你自己登录的浏览器会话中按计划读取你启用的招聘门户的新职位，bot 用你配置的 AI 供应商对照你编写的事实档案为每个职位打 0–100 分，并基于你的基础信生成定制 CV 与求职信，规则是不得编造你没有的经历。另提供投递跟踪、10 天跟进提醒、Excel 导出、离线 HTML 看板与 STAR 面试准备。默认经 Claude Code CLI 调用，无服务器、无账号，支持英语/西语界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器扩展在你自己的登录会话中按计划抓取新职位
- 对照用户手写事实档案打 0–100 分并列出符合/不符合的要求
- 生成定制一页 CV（西/英/加泰罗尼亚语）与基于基础信的求职信
- 投递跟踪、10 天跟进提醒、Excel 导出与离线 HTML 看板

## 适用场景

- 自动追踪多个招聘门户的新职位并按个人背景打分
- 用 Telegram 接收职位卡片并一键生成 CV 和求职信
- 记录投递并跟进 10 天未回复的申请
- 基于个人档案生成 STAR 面试准备材料

## 场景标签

`AI 写作` `网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  A self-hosted job-search assistant that does the tedious scrolling for you.
> L13:  against a profile of facts you wrote, and drafts a tailored CV and cover letter, all from Telegram.
> L46: - **A Python bot** that receives those offers over a private, loopback-only connection, judges each one with the AI

## 星数曲线

```mermaid
xychart-beta
    title "SPujol98/lazyhunt 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-21 6 → 2026-12-22 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b2c0253f4572` · [字段定义](../../DATASET.md)*
