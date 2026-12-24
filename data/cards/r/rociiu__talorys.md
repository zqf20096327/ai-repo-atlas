# rociiu/talorys

⭐ 1,506 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/rociiu/talorys) · [官网](https://rociiu.github.io/talorys/) · 个人维护 · 中文 README

**部署在用户自有 Cloudflare 账户中的个人 AI 助手**

开源个人 AI 助手，完全运行在用户自己的 Cloudflare 账户内：聊天（SSE 流式输出、工具调用审批卡）、持久记忆（可检索编辑）、任务/笔记/项目管理、基于 Durable Object 定时器的提醒与自动化。单用户设计，无注册、无遥测，数据存于单个 SQLite Durable Object。聊天模型用 Workers AI 的 GLM-4.7-flash，适配 Cloudflare 免费套餐的每日配额；AI 不可用时任务、笔记等核心功能仍可运行。Web 搜索、语义召回、远程 MCP 为可选功能，默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令部署到自有 Cloudflare 账户（npx create-talorys@latest）
- 可检视、可编辑的持久记忆与记忆历史追踪
- 事件 webhook + Trigger→Conditions→Actions 规则引擎，无需 AI 也能运行
- 免费套餐友好：每日 AI 配额耗尽后其余功能照常工作

## 适用场景

- 在自有云账户中搭建不依赖第三方服务商的个人 AI 助手
- 通过聊天管理任务、笔记并设定提醒与例行自动化
- 接收 GitHub / Home Assistant / iOS 快捷指令的 webhook 触发自动化

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L20:  Talorys is a free, open-source personal AI assistant that runs entirely inside
> L41: - **Private chat** — streaming SSE responses, Markdown rendering, clickable tool activity chips, and explicit appro
> L101: |**Workers AI**|Chat model (`@cf/zai-org/glm-4.7-flash`)|Yes, daily allocation|

## 星数曲线

```mermaid
xychart-beta
    title "rociiu/talorys 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1479 --> 1508
    line [1481, 1486, 1493, 1497, 1498, 1500, 1501, 1502, 1503, 1502, 1503, 1505, 1504, 1505, 1506, 1506]
```

2026-11-25 1,481 → 2026-12-24 1,506（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e76af4b7d974` · [字段定义](../../DATASET.md)*
