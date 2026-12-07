# shibing624/agentica

⭐ 371 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/shibing624/agentica) · [官网](https://shibing624.github.io/agentica/) · 个人维护 · 中文 README

**开发者与个人用户的多端 AI Agent 工作台与框架**

运行在本机的 AI Agent 工作台与框架，提供桌面端、CLI、本地 Web、IM（微信/飞书/Telegram 等）四种使用入口，并发布 Python SDK（PyPI `agentica`）与 npm SDK（`@agentica-ai/sdk`）。核心机制包括：子任务派生与后台进程、多终端共享本地记忆、经验沉淀为可复用 Skill 的自进化、长会话的上下文压缩与换窗交接。对 DeepSeek、智谱、通义千问、Kimi、豆包及 OpenAI、Claude 等模型做适配并支持会话内切换。Apache 2.0 协议，桌面端提供 macOS/Windows/Linux 安装包。README 中的对比表与基准分数属项目自述，未经第三方核验。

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

- 多终端入口（Desktop/CLI/Web/IM）共享同一套本地记忆与技能
- Agent 派生只读子任务与后台进程，`/worktree` 分支隔离多会话并行
- 长期记忆自动记录，经验沉淀为可复用 Skill
- 提供 Python 与 TypeScript SDK 供二次开发

## 适用场景

- 在终端里用多个会话并行写代码、查 Bug
- 通过微信/Telegram 在手机上远程指挥电脑上的任务
- 把 Agent 嵌入自己的 Python 或 Node 服务

## 场景标签

`Agent 框架` `Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7:  跑在你自己电脑上的全能 AI 工作台。 桌面端、CLI 终端、本地网页、手机微信随时开干，记忆与技能越用越熟 —— 同时提供 Python & TypeScript SDK。
> L34: |**🐍 Python SDK & 📦 npm SDK**|把 Agent 嵌入你自己的 Python 服务或 Node / TypeScript 应用|Python 5 分钟上手 · TypeScript SDK (`@agen
> L79: |**模型选择**|✅ 多厂商自由切换（国产 / 海外 / 本地 Ollama）|仅 Claude|仅 OpenAI|

## 星数曲线

```mermaid
xychart-beta
    title "shibing624/agentica 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 356 --> 372
    line [357, 360, 363, 364, 365, 366, 367, 368, 367, 368, 369, 371]
```

2026-11-07 357 → 2026-12-07 371（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `a2470e9d87d5` · [字段定义](../../DATASET.md)*
