# shibing624/agentica

⭐ 373 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/shibing624/agentica) · [官网](https://shibing624.github.io/agentica/) · 个人维护 · 中文 README

**给个人用户的多终端 AI Agent 工作台与框架**

提供桌面端、CLI、本地 Web 与手机 IM 四种使用入口，共享同一套本地记忆、技能与会话记录；另以 Python 与 npm SDK 形式供二次开发。核心机制包括子任务并行分派与后台进程、长程任务的事件驱动监控（supervise / agentica watch）、自动沉淀的长期记忆与可复用 Skill、Worktree 分支隔离，以及上下文换窗压缩。对多家模型厂商适配并可在会话中切换；数据与记忆保存在本地。Apache 2.0 协议。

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

- Desktop / CLI / Web / 微信 IM 多端共享记忆与技能
- 多会话组队：子任务并行、后台进程、Worktree 分支隔离
- 长期记忆自动沉淀与经验转为可复用 Skill（含 skill 准入门控）
- Python 与 TypeScript SDK 支持二次开发

## 适用场景

- 在终端里写代码、查 Bug，多窗口并行处理任务
- 出门在外用微信远程查看和指挥本机任务
- 把 Agent 嵌入自己的 Python/Node 服务
- 长会话实验中靠记忆与上下文管理保持进度

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7:  跑在你自己电脑上的全能 AI 工作台。 桌面端、CLI 终端、本地网页、手机微信随时开干，记忆与技能越用越熟 —— 同时提供 Python & TypeScript SDK。
> L34: |**🐍 Python SDK & 📦 npm SDK**|把 Agent 嵌入你自己的 Python 服务或 Node / TypeScript 应用|Python 5 分钟上手 · TypeScript SDK (`@agen
> L117: 软件本身。同一套 agent harness，既是本机工作台（Desktop、CLI、Web、IM），也是可嵌入线上服务的 Python 与 TypeScript SDK：

## 星数曲线

```mermaid
xychart-beta
    title "shibing624/agentica 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 364 --> 374
    line [365, 366, 367, 368, 367, 368, 369, 371, 372, 373, 373]
```

2026-11-19 365 → 2026-12-18 373（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `82dd984f3cb3` · [字段定义](../../DATASET.md)*
