# FFatTiger/hob

⭐ 143 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/FFatTiger/hob) · [官网](https://hob-bot.com) · 个人维护 · 中文 README

**自托管的个人助理：后台任务、多助理协作、行动前确认**

单用户自托管个人助理，运行在自己的机器或服务器上，使用自己的模型 API key。主助理将请求转为后台 job 并在侧边栏展示实时步骤；每个助理有各自的职责、规则、技能与日程，规则决定哪些操作需用户确认。支持助理间委托、群组协作、插件市场（工具插件与 MCP 服务器）、知识库、记忆存储、云桌面浏览器操作与入站 Webhook。界面提供英文与中文，需要 Node.js 22 及以上。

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

- 后台 job 机制：长任务在后台运行并回传结果到对话
- 规则驱动的行动确认：可保存为规则避免重复询问
- 多助理群组协作、任务委托与共享待办列表
- 插件市场支持工具插件、provider 插件与任意 MCP 服务器

## 适用场景

- 在自己服务器上托管一个使用自有模型 key 的个人助理
- 让助理以后台任务方式处理耗时工作并追踪进度
- 通过日程与检查脚本让助理在有事发生时才唤醒
- 把手机自动化脚本、GitHub push 等事件通过 webhook 触发助理任务

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A self-hosted personal assistant. Tell it what you need: it handles small things on the spot,
> L27: - **You talk to assistants.** Each assistant has its own duties, rules, skills and schedules. It handles small requ
> L86: - **Models**: built-in providers such as Anthropic, OpenAI, Google, DeepSeek and OpenRouter only need an API key; a

## 星数曲线

```mermaid
xychart-beta
    title "FFatTiger/hob 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 71 --> 149
    line [77, 78, 80, 88, 95, 96, 103, 104, 105, 108, 111, 112, 118, 130, 133, 135, 136, 137, 140, 141, 143, 143]
```

2026-11-20 77 → 2026-12-19 143（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `005a32cb5568` · [字段定义](../../DATASET.md)*
