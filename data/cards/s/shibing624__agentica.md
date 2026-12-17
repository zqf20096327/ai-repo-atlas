# shibing624/agentica

⭐ 373 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/shibing624/agentica) · [官网](https://shibing624.github.io/agentica/) · 个人维护 · 中文 README

**给个人开发者的多端 AI Agent 工作台与框架**

一个 AI Agent 框架与本机工作台：同一套本地记忆、技能与会话记录可在桌面端、CLI、本地 Web、手机微信/IM 四种终端间延续使用，另提供 Python 与 TypeScript SDK 用于二次开发。核心机制包括子任务并行与后台长命令监控（supervise/watch）、自动沉淀长期记忆与可复用 Skill、上下文压缩换窗，以及对多家模型厂商的自由切换。桌面端提供 macOS/Windows/Linux 安装包，协议为 Apache 2.0。README 中部分版本条目标注为 Unreleased。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面端、CLI、本地 Web、微信/IM 多端共享同一套记忆与会话
- 子任务并行、后台进程与事件驱动的长程任务监控
- 自动沉淀长期记忆与可复用 Skill，支持技能自进化
- 提供 Python SDK（agentica）与 npm SDK（@agentica-ai/sdk）

## 适用场景

- 在终端里写代码、查 Bug 并开多窗口并行处理任务
- 出门在外用微信远程查看并指挥本机上的任务
- 把 Agent 能力嵌入自己的 Python/Node 服务
- 让多天实验通过事件驱动监控而非定时唤醒模型

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7:  跑在你自己电脑上的全能 AI 工作台。 桌面端、CLI 终端、本地网页、手机微信随时开干，记忆与技能越用越熟 —— 同时提供 Python & TypeScript SDK。
> L118: 软件本身。同一套 agent harness，既是本机工作台（Desktop、CLI、Web、IM），也是可嵌入线上服务的 Python 与 TypeScript SDK：
> L34: |**🐍 Python SDK & 📦 npm SDK**|把 Agent 嵌入你自己的 Python 服务或 Node / TypeScript 应用|Python 5 分钟上手 · TypeScript SDK (`@agen

## 星数曲线

```mermaid
xychart-beta
    title "shibing624/agentica 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 363 --> 374
    line [364, 365, 366, 367, 368, 367, 368, 369, 371, 372, 373, 373]
```

2026-11-18 364 → 2026-12-17 373（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `dcb158e33ace` · [字段定义](../../DATASET.md)*
