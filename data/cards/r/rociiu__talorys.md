# rociiu/talorys

⭐ 1,505 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/rociiu/talorys) · [官网](https://rociiu.github.io/talorys/) · 个人维护 · 中文 README

**部署到自己 Cloudflare 账户的个人 AI 助手**

开源的单用户个人 AI 助手，完全运行在用户自己的 Cloudflare 账户内，无开发者运营的服务器、数据库或账号。功能覆盖流式聊天、可检索编辑的持久记忆、任务/笔记/项目管理、基于 Durable Object 定时提醒与自动化、Webhook 事件接入、可选远程 MCP 服务器与网页搜索。聊天模型使用 Workers AI 的 glm-4.7-flash，按免费额度每日分配，AI 不可用时任务、笔记、提醒等基础功能仍可运行。通过 npx 一条命令引导部署，MIT 许可，无遥测。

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

- 一条 npx 命令引导部署到自有 Cloudflare 账户，数据存于自己的 Durable Object
- 持久记忆可查看/搜索/编辑/删除，可选语义召回（默认关闭）
- 聊天操作带审批卡片，破坏性或外部动作需用户确认
- 适配 Cloudflare 免费套餐，每日 AI 配额用尽后其余功能不受影响

## 适用场景

- 搭建一个数据完全归自己掌控的个人 AI 助手
- 用自然语言管理个人任务、笔记与日程提醒
- 通过 Webhook 接入 GitHub、Home Assistant 等触发自动化

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20:  Talorys is a free, open-source personal AI assistant that runs entirely inside
> L41: - **Private chat** — streaming SSE responses, Markdown rendering, clickable tool activity chips, and explicit appro
> L101: |**Workers AI**|Chat model (`@cf/zai-org/glm-4.7-flash`)|Yes, daily allocation|

## 星数曲线

```mermaid
xychart-beta
    title "rociiu/talorys 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 1470 --> 1506
    line [1473, 1475, 1477, 1481, 1486, 1493, 1497, 1498, 1500, 1501, 1502, 1503, 1502, 1503, 1503]
```

2026-11-19 1,473 → 2026-12-18 1,503（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c797b5b90551` · [字段定义](../../DATASET.md)*
