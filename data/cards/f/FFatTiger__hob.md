# FFatTiger/hob

⭐ 111 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/FFatTiger/hob) · 个人维护 · 中文 README

**自托管个人 AI 助手：后台任务执行、多助手协作、行动前征询**

以 Node.js 单进程运行的自托管个人助手：主助手将耗时请求交给后台作业执行，侧栏实时展示作业步骤并把结果回传对话；每个助手拥有独立的职责、规则、技能与定时任务，规则决定哪些操作需人工确认。支持多助手群组协作与请求转派，完成任务可沉淀为版本化技能，提供结构化卡片交互、插件市场（GitHub/Cloudflare/Gmail 等工具插件）、知识库、记忆、本地密码库与可选云端桌面。单用户设计，数据存于本地，使用自己的模型 API key。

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

- 后台作业执行长任务，规则决定哪些操作需确认
- 多助手群组协作、请求转派与定时任务（带检查脚本）
- 插件市场含工具插件、provider 插件与任意 MCP 服务器接入
- 内置知识库（混合检索与引用溯源）、本地密码库与记忆存储

## 适用场景

- 把耗时任务交给后台作业，随时查看进度并接收结果
- 让多个专职助手分工协作处理日常事务
- 自托管环境下用自己的模型 key 搭建个人助手
- 在手机浏览器上跟进助手的工作与通知

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A self-hosted personal assistant. Tell it what you need: it handles small things on the spot,
> L21: - **You talk to assistants.** Each assistant has its own duties, rules, skills and schedules. It handles small requ
> L74: - **Models**: built-in providers such as Anthropic, OpenAI, Google, DeepSeek and OpenRouter only need an API key; a

## 星数曲线

```mermaid
xychart-beta
    title "FFatTiger/hob 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 37 --> 117
    line [43, 58, 61, 63, 64, 65, 69, 70, 71, 77, 78, 80, 88, 95, 96, 103, 104, 105, 108, 111, 111]
```

2026-11-08 43 → 2026-12-06 111（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `eb3548293ff6` · [字段定义](../../DATASET.md)*
