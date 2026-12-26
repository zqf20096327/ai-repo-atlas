# FFatTiger/hob

⭐ 174 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/FFatTiger/hob) · [官网](https://hob-bot.com) · 个人维护 · 中文 README

**自托管个人助理：后台任务执行、多助手协作、行动前确认**

单用户自托管 Web 应用，运行在自己的机器或服务器上，使用自己的模型 API key。主助手将请求转为后台任务，侧边面板实时展示执行步骤并回传结果；每个助手有各自的职责、规则、技能与定时任务，全局与助手级规则决定哪些操作需用户确认。支持助手间委托与群组协作、知识库、云桌面浏览器、应用托管、入站 webhook 触发。界面提供英文与中文，需 Node.js 22 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台任务系统：任务卡片实时转写，结果回传对话
- 规则驱动的人工确认机制，确认可保存为规则
- 助手群组协作、委托与定时任务（带前置检查脚本）
- 插件市场含工具插件与 provider 插件，支持任意 MCP server 作为自定义插件

## 适用场景

- 让助手在后台执行耗时任务并跟踪进度
- 把多个助手组成团队处理多步骤工作
- 用定时脚本监视变化，仅在发现新内容时唤醒助手
- 通过 webhook 把外部事件接入助手工作流

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A self-hosted personal assistant. Tell it what you need: it handles small things on the spot,
> L16: > The interface is available in English and Chinese. Hob is a single-user app that runs on your own machine or serv
> L28: - **You talk to assistants.** Each assistant has its own duties, rules, skills and schedules. It handles small requ

## 星数曲线

```mermaid
xychart-beta
    title "FFatTiger/hob 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 89 --> 181
    line [96, 103, 104, 105, 108, 111, 112, 118, 130, 133, 135, 136, 137, 140, 141, 143, 144, 146, 163, 166, 170, 172, 174]
```

2026-11-27 96 → 2026-12-26 174（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b1c6200007a3` · [字段定义](../../DATASET.md)*
