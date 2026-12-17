# FFatTiger/hob

⭐ 141 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/FFatTiger/hob) · [官网](https://hob-bot.com) · 个人维护 · 中文 README

**自托管的个人 AI 助手：后台任务、多助理协作与行动前确认**

单用户自托管助手，运行在自己的机器或服务器上，使用自己的模型 API key。主助理将请求交给后台任务执行，任务卡片实时展示过程；全局与助理级规则决定哪些操作需人工确认，确认可存为规则避免重复询问。助理间可委派请求、组成团队协作；完成的方法可沉淀为版本化技能。内置主页/信息流、聊天内结构化卡片、应用托管、云桌面浏览器、插件市场（GitHub/Gmail/Bitwarden/MCP 服务器）、知识库与本地记忆。支持中文与英文界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 助理-任务分离：长任务交给后台 job，结果回流对话
- 规则驱动的行动前确认机制，确认可固化为规则
- 助理团队分组协作、@ 指定成员、待办列表跟踪进度
- 插件市场含工具插件、provider 插件与任意 MCP 服务器接入

## 适用场景

- 把重复的调研/整理工作交给后台任务并跟踪执行过程
- 为不同事务创建专属助理并设定各自的规则与日程
- 让助理在执行敏感操作前先征得同意
- 通过插件接入 GitHub、邮箱、密码库等外部工具

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A self-hosted personal assistant. Tell it what you need: it handles small things on the spot,
> L21: - **You talk to assistants.** Each assistant has its own duties, rules, skills and schedules. It handles small requ
> L94: You need Node.js 22 or newer and an API key for at least one model provider.

## 星数曲线

```mermaid
xychart-beta
    title "FFatTiger/hob 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 64 --> 148
    line [71, 77, 78, 80, 88, 95, 96, 103, 104, 105, 108, 111, 112, 118, 130, 133, 135, 136, 137, 140, 141]
```

2026-11-18 71 → 2026-12-17 141（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b9813a1edbb1` · [字段定义](../../DATASET.md)*
