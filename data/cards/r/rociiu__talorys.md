# rociiu/talorys

⭐ 1,502 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/rociiu/talorys) · [官网](https://rociiu.github.io/talorys/) · 个人维护

**部署在自己 Cloudflare 账户的个人 AI 助手（聊天/记忆/任务/提醒）**

运行在用户自己 Cloudflare 账户内的单用户个人 AI 助手：提供流式聊天、可查看/编辑/删除的记忆管理、任务笔记项目 CRUD、AI 任务规划卡片、基于 Durable Object 闹钟的定时提醒与例程，以及 GitHub/Home Assistant 等来源的 webhook 事件接入。架构上浏览器连接 Cloudflare Pages 前端，经 service binding 调用无公开 URL 的 agent Worker，数据存于单个 SQLite Durable Object，无遥测。聊天模型使用 Workers AI 的 @cf/zai-org/glm-4.7-flash，依赖免费额度，AI 不可用或额度耗尽时其余功能照常运行。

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

- 一条命令 npx create-talorys@latest 部署到自己的 Cloudflare 账户
- 记忆管理支持语义召回（可选）与随时间变化的事实历史
- AI 规划、分类与 Web 搜索默认关闭，变更类工具调用需用户审批
- 单用户设计，无遥测/追踪代码，支持 JSON 备份导出

## 适用场景

- 在自有 Cloudflare 账户里搭建个人 AI 助手，不依赖第三方服务
- 通过对话管理任务、笔记、项目并接收定时提醒
- 接入 GitHub/Home Assistant/iOS 快捷指令的 webhook 自动创建任务或通知

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: Talorys is a free, open-source personal AI assistant that runs entirely inside
> L79: |Workers AI|Chat model (`@cf/zai-org/glm-4.7-flash`)|Yes, daily allocation|

## 星数曲线

```mermaid
xychart-beta
    title "rociiu/talorys 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1372 --> 1513
    line [1383, 1455, 1460, 1463, 1465, 1468, 1469, 1470, 1473, 1475, 1477, 1481, 1486, 1493, 1497, 1498, 1500, 1501, 1502]
```

2026-11-07 1,383 → 2026-12-07 1,502（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5dffa999bf1f` · [字段定义](../../DATASET.md)*
