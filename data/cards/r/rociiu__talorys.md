# rociiu/talorys

⭐ 1,512 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/rociiu/talorys) · [官网](https://rociiu.github.io/talorys/) · 个人维护 · 中文 README

**部署在你自己 Cloudflare 账户里的单用户个人 AI 助手**

开源个人 AI 助手，完全运行在用户自己的 Cloudflare 账户内：提供流式聊天、可查看/编辑/删除的持久记忆、任务/笔记/项目管理、基于 Durable Object 闹钟的定时提醒与自动化，以及可选的 R2 私人文件库、远程 MCP 服务器接入和网络搜索。通过 npx create-talorys 一条命令完成引导式部署到 Workers 免费套餐，默认使用 Workers AI 的 glm-4.7-flash 模型，单用户设计、无遥测，且在 AI 配额用尽时核心功能仍可运行。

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

- 一条命令部署到自己的 Cloudflare 账户（Workers 免费套餐可运行）
- 可检查、搜索、编辑、删除的持久记忆，仅发送最相关记忆给模型
- 对话中交互式任务规划：先出可编辑计划卡，确认后一次性创建
- 聊天与提醒之外支持 webhooks、MCP 工具、Web Push 加密通知

## 适用场景

- 在自有云账户里搭建不留数据给第三方的私人 AI 聊天与记事助手
- 用自然语言让 AI 帮我规划任务并把计划一次性建成
- 接收 GitHub / Home Assistant / iOS 快捷指令的 webhook 自动创建任务和提醒
- 在免费套餐额度内运行个人 AI agent，不依赖厂商托管账号

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L22:  Talorys is a free, open-source personal AI assistant that runs entirely inside
> L44: - **Today** — a calm daily overview with your focus tasks, overdue and upcoming work, project activity, reminders, 
> L106: |**Workers AI**|Chat model (`@cf/zai-org/glm-4.7-flash`)|Yes, daily allocation|

## 星数曲线

```mermaid
xychart-beta
    title "rociiu/talorys 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1496 --> 1513
    line [1497, 1498, 1500, 1501, 1502, 1503, 1502, 1503, 1505, 1504, 1505, 1506, 1507, 1509, 1510, 1509, 1512, 1512]
```

2026-12-02 1,497 → 2027-01-01 1,512（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3264d62d6ede` · [字段定义](../../DATASET.md)*
