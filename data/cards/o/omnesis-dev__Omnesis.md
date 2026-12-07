# omnesis-dev/Omnesis

⭐ 71 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/omnesis-dev/Omnesis) · [官网](https://omnesis.dev) · 组织维护

**自托管个人数据聚合索引：搜索并可对全量数据提问**

在自有机器上运行的开源个人数据平台：通过收集器同步 Gmail、WhatsApp、Telegram、iMessage、笔记、日历、文件、健康与银行等 40 多个来源，合并为单一搜索索引，支持关键词与语义混合检索、结构化过滤和 SQL 查询。人物图把跨平台的邮箱、电话、姓名归并为同一人，引用图连接线程、附件与被引用文档。内置 agent 基于索引回答问题并给出引用，也可通过 MCP 接入外部 agent（Claude、ChatGPT 等），支持访问级别控制与隐私审查。需 macOS/Linux 安装器或 Docker，Windows 仅可手动源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 40+ 数据来源同步到本地搜索索引，关键词+语义混合检索与 SQL
- 人物图与引用图跨来源归并联系人、线程与附件
- 内置沙箱 agent 带引用回答，外部 agent 经 OAuth MCP 接入
- 数据保留在自有机器，无账户，静息加密

## 适用场景

- 在一个入口搜索邮件、聊天记录、笔记与健康数据
- 用 agent 追问跨来源问题并查看引用出处
- 让 Claude 或 ChatGPT 经 MCP 受控访问个人数据

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L15: Omnesis syncs your email, messages, notes, calendars, tasks, contacts, files, health data, finances, meetings, phot
> L19: On top sits a built-in **agent**, in the web portal and the iOS and Android apps, that answers questions from your 
> L111: **The built-in agent** is off until you give it a model. It can run entirely on a local model, on a cloud provider

## 星数曲线

```mermaid
xychart-beta
    title "omnesis-dev/Omnesis 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 24 --> 75
    line [28, 48, 50, 51, 52, 53, 55, 59, 63, 65, 66, 69, 70, 71]
```

2026-11-07 28 → 2026-12-07 71（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `6514409aad96` · [字段定义](../../DATASET.md)*
