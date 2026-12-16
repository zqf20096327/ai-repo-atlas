# rociiu/talorys

⭐ 1,503 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/rociiu/talorys) · [官网](https://rociiu.github.io/talorys/) · 个人维护

**部署在自己 Cloudflare 账户的单用户个人 AI 助手**

在用户自己的 Cloudflare 账户内运行的开源个人 AI 助手，提供流式聊天、可查看/编辑/删除的记忆管理、任务/笔记/项目 CRUD、定时提醒与例行任务，以及由聊天描述生成可确认任务计划的 AI 规划。数据存于单个 SQLite Durable Object，无遥测。聊天模型使用 Workers AI 的 glm-4.7-flash，免费额度用尽时其余功能仍可运行；支持可选语义召回、Web 搜索、远程 MCP 服务器集成与 Web Push 推送。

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

- 一条命令部署到用户自己的 Cloudflare 账户（npx create-talorys）
- 记忆管理：事实/偏好可查看编辑删除，支持随时间变化的事实历史
- AI 任务规划以交互卡片呈现，确认前不创建任何内容
- 事件摄入 webhook 与确定性 Trigger→Conditions→Actions 规则

## 适用场景

- 在私有云端保存个人记忆、任务与笔记并对话管理
- 用自然语言描述目标生成可确认的任务计划
- 接收 GitHub/Home Assistant 等 webhook 自动创建任务或提醒
- 在 Cloudflare 免费额度内自托管个人助手

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Talorys is a free, open-source personal AI assistant that runs entirely inside
> L27: - **A private assistant** — chat with streaming responses, Markdown and tool activity indicators.
> L79: |Workers AI|Chat model (`@cf/zai-org/glm-4.7-flash`)|Yes, daily allocation|

## 星数曲线

```mermaid
xychart-beta
    title "rociiu/talorys 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-16"]
    y-axis "stars" 1466 --> 1506
    line [1469, 1470, 1473, 1475, 1477, 1481, 1486, 1493, 1497, 1498, 1500, 1501, 1502, 1503, 1502, 1503]
```

2026-11-17 1,469 → 2026-12-16 1,503（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `cd6e7184ac07` · [字段定义](../../DATASET.md)*
