# rociiu/talorys

⭐ 1,503 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/rociiu/talorys) · [官网](https://rociiu.github.io/talorys/) · 个人维护

**部署在你自己 Cloudflare 账户中的个人 AI 助手**

运行于用户自有 Cloudflare 账户的开源单用户 AI 助手，提供流式聊天、可编辑记忆与记忆历史、任务/笔记/项目管理、Durable Object 定时提醒与自动化、加密 Web Push 通知，并支持 GitHub/Home Assistant webhook 事件接入与远程 MCP 工具调用。数据全部存于账户内的 SQLite Durable Object，无遥测；Workers AI 日额度用尽后非 AI 功能仍可用。一条 npx 命令完成引导式部署，适配 Cloudflare 免费套餐。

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

- 一条 npx create-talorys 命令部署到自有 Cloudflare 账户
- 可检查/编辑/删除的持久记忆与记忆历史追踪
- 确定性 Trigger→Conditions→Actions webhook 自动化，可选 AI 分类默认关闭
- 端到端加密 Web Push 推送与按日 AI 用量护栏

## 适用场景

- 在个人 Cloudflare 账户中自托管一个私人 AI 助手
- 用聊天管理任务、笔记与项目并接收定时提醒
- 通过 webhook 把 GitHub、Home Assistant 等事件接入自动化

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20:  Talorys is a free, open-source personal AI assistant that runs entirely inside
> L43: - **Interactive AI task planning** — describe a goal (*"Plan the tasks to launch my iOS app next month"*) and Talor
> L100: |**Workers AI**|Chat model (`@cf/zai-org/glm-4.7-flash`)|Yes, daily allocation|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d6f90d8038b0` · [字段定义](../../DATASET.md)*
