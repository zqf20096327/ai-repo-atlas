# r2hu1/openbots

⭐ 31 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/r2hu1/openbots) · [官网](https://openbotss.vercel.app) · 组织维护

**自托管 AI 代理团队平台：让代理操作应用与工具交付成果**

OpenBots 是一个开源、可自托管的 AI 代理平台：用户可创建具有独立人格、持久记忆与专属 Daytona 隔离云沙箱的多个代理，让其在后台研究、写代码、操作应用并交付结果。核心机制包括流式对话工作区、跨会话记忆工具、可读化活动流、交互式 Artifacts 渲染（HTML/PDF/DOCX/XLSX）、基于 Trigger.dev 的持久定时任务，以及经 Composio 与 MCP 的 200+ SaaS 集成；需要 PostgreSQL 与 LLM 提供商密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个代理拥有独立人格、持久记忆与隔离 Daytona 云沙箱
- 后台定时任务由 Trigger.dev 驱动，服务器重启后可恢复
- 经 Composio 与 MCP 接入 200+ SaaS 工具连接
- 支持浏览器/桌面自动化及人机协作接管（HITL）

## 适用场景

- 让代理定时巡检 GitHub issues 并生成摘要
- 给代理配置工具让它自动完成邮件、文档等交付物
- 搭建自托管的个人 AI 代理工作台

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Build a team of AI agents that research, write and execute code, use your apps, and run tasks in the background. Eac
> L28: - **Model Intelligence**: Select from state-of-the-art reasoning models like Google's Gemini, Anthropic Claude, Ope
> L139:  Add your PostgreSQL database URL, your LLM provider key (e.g. `GEMINI_API_KEY`), and optionally `DAYTONA_API_KEY`

## 星数曲线

```mermaid
xychart-beta
    title "r2hu1/openbots 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 19 --> 32
    line [20, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-27 20 → 2026-12-26 31（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `88ab0d51420d` · [字段定义](../../DATASET.md)*
