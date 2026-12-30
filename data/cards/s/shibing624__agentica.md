# shibing624/agentica

⭐ 374 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/shibing624/agentica) · [官网](https://shibing624.github.io/agentica/) · 个人维护 · 中文 README

**给个人用户的多终端 AI Agent 工作台与框架**

一个可在本机运行的多终端 AI Agent 工作台，提供桌面端、CLI、本地 Web 与微信/IM 四种使用入口，共享同一套本地记忆、技能与会话记录；同时提供 Python 与 TypeScript SDK 供二次开发。核心机制包括子任务并行与后台进程、worktree 分支隔离、长期记忆自动沉淀为可复用 Skill、上下文满窗换窗压缩，以及通过 pre-commit 门控防止技能污染的自进化准入。支持接入多家国内外模型并随时切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Desktop/CLI/Web/微信 IM 四端共享记忆、技能与会话
- 子任务并行、后台执行与事件驱动长程监控（supervise/watch）
- 长期记忆沉淀为 Skill，含 pre-commit 门控防技能污染
- 四层正交 Python SDK（create_model/run/Middleware/Toolsets）

## 适用场景

- 在终端里多窗口并行处理编码、查 Bug 任务
- 出门用手机微信远程查看进展并指挥本机
- 用 SDK 嵌入线上服务构建多智能体应用
- 长程实验任务的自动化监控与汇报

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  跑在你自己电脑上的全能 AI 工作台。 桌面端、CLI 终端、本地网页、手机微信随时开干，记忆与技能越用越熟 —— 同时提供 Python & TypeScript SDK。
> L34: |**🐍 Python SDK v2 & 📦 npm SDK**|四层正交 Python SDK（`create_model`、`run`/`stream`/`Event`、`Middleware`、`Toolsets`、`Pre
> L132: 软件本身。同一套 agent harness，既是本机工作台（Desktop、CLI、Web、IM），也是可嵌入线上服务的 Python 与 TypeScript SDK：

## 星数曲线

```mermaid
xychart-beta
    title "shibing624/agentica 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-28", "2026-12-30"]
    y-axis "stars" 366 --> 375
    line [368, 367, 368, 369, 371, 372, 373, 374, 374]
```

2026-12-01 368 → 2026-12-30 374（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e9ed84019b67` · [字段定义](../../DATASET.md)*
