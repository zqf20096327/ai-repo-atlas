# FFatTiger/hob

⭐ 146 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/FFatTiger/hob) · [官网](https://hob-bot.com) · 个人维护 · 中文 README

**自托管的个人 AI 助手：后台任务、多助手协作、行动前确认**

单用户自托管应用，在自己的机器或服务器上运行，使用自己的模型 API key。用户与多个助手对话：助手各自拥有职责、规则、技能与日程，短请求即时处理，长工作交给后台作业并实时展示执行步骤；按规则判断哪些操作需用户确认。支持助手间任务委派、群组协作、待办清单、知识库、网页信息流、聊天内卡片、插件市场与云端桌面（浏览器屏幕）。提供 npm、Docker 与源码部署方式，界面支持中英文。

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

- 后台作业机制：长工作作为任务运行，实时跟随步骤，结果回到对话
- 规则驱动的人工确认机制，确认可保存为规则
- 多助手群组协作、任务委派与日程唤醒（含检查脚本）
- 插件市场：工具插件与 provider 插件，任意 MCP server 可作自定义插件

## 适用场景

- 让助手在后台替我跑长任务并随时查看进度
- 把多个助手组成团队分工处理一组工作
- 通过 webhook 让外部程序（脚本、GitHub 推送）触发助手任务
- 用知识库绑定助手并让回答引用来源

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A self-hosted personal assistant. Tell it what you need: it handles small things on the spot,
> L15: > The interface is available in English and Chinese. Hob is a single-user app that runs on your own machine or serv
> L86: - **Models**: built-in providers such as Anthropic, OpenAI, Google, DeepSeek and OpenRouter only need an API key; a

## 星数曲线

```mermaid
xychart-beta
    title "FFatTiger/hob 星数(近 22 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 72 --> 152
    line [78, 80, 88, 95, 96, 103, 104, 105, 108, 111, 112, 118, 130, 133, 135, 136, 137, 140, 141, 143, 144, 146]
```

2026-11-22 78 → 2026-12-21 146（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `accceb7f3899` · [字段定义](../../DATASET.md)*
