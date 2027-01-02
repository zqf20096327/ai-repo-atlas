# omnesis-dev/Omnesis

⭐ 121 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/omnesis-dev/Omnesis) · [官网](https://omnesis.dev) · 组织维护

**自托管的个人数字生活索引与搜索：40+来源汇入本地索引并支持 agent 问答**

Omnesis 将邮件、消息、笔记、日历、任务、文件、健康、财务等 40+ 数据源同步到用户自有的机器上，构建统一搜索索引，支持关键词与语义混合检索、结构化过滤及对数值数据的 SQL 查询。内置人物图与引用图，跨平台合并联系人并链接线程/附件/文档。提供内置 agent（含隐私审查）与通过 MCP 接入外部 agent（Claude、ChatGPT 等）的通道，连接按来源和权限授权。安装器支持 macOS/Linux，Windows x64 需手动从源码运行；项目当前为 alpha 阶段，许可证为 AGPL v3。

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

- 40+ 数据源同步到自有机器的统一搜索索引，支持混合检索与 SQL
- 人物图与引用图：跨平台合并同一联系人、链接线程与附件
- 内置带引用回答的沙箱 agent，可完全运行在本地模型上
- 通过 MCP 端点接入外部 agent，按连接授予 Answer/Direct/Notes 权限级别

## 适用场景

- 在一个入口搜索和检索跨邮箱、聊天、笔记、文件的个人数据
- 向 agent 提问消费记录、健康趋势、联系人近况并获得引用出处
- 让 Claude/ChatGPT 等外部 agent 经 MCP 只读访问自建索引
- 本地优先地管理个人隐私数据，控制哪些内容可离开机器

## 场景标签

`知识库管理` `语义搜索` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: Omnesis syncs your email, messages, notes, calendars, tasks, contacts, files, health data, finances, meetings, phot
> L22: On top sits a built-in **agent**, in the web portal and the iOS and Android apps, that answers questions from your 

## 星数曲线

```mermaid
xychart-beta
    title "omnesis-dev/Omnesis 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 64 --> 125
    line [69, 70, 71, 73, 75, 76, 78, 79, 80, 81, 84, 94, 110, 113, 119, 120, 120]
```

2026-12-04 69 → 2027-01-02 120（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `296c449c7c7c` · [字段定义](../../DATASET.md)*
