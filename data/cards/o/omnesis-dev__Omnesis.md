# omnesis-dev/Omnesis

⭐ 80 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/omnesis-dev/Omnesis) · [官网](https://omnesis.dev) · 组织维护

**自托管个人数据索引：聚合 40+ 来源，支持混合搜索与带引用的问答**

将邮件、消息、笔记、日历、文件、健康、财务等 40+ 数据源同步到自有机器上的单一索引；搜索同时支持关键词与语义排序，并提供结构化过滤与对数值数据的 SQL 查询。内置人物图与引用图做跨平台身份归并与文档关联；提供沙盒内置 agent（带引用回答、隐私审查）及 MCP 端点供外部 agent（经 OAuth 批准、按来源与权限限定）接入。安装脚本支持 macOS/Linux，Windows x64 需手动从源码运行，当前处于 alpha 阶段。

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

- 40+ 数据源聚合为本地混合索引（关键词+语义+SQL）
- 人物图与引用图实现跨平台归并与文档关联
- 沙盒内置 agent 带引用回答，可完全本地模型运行
- MCP 单端点接入外部 agent，三种访问级别可审计

## 适用场景

- 用一句话跨邮件、聊天、笔记检索某人的全部往来
- 自托管聚合健康、消费与日程数据并做趋势查询
- 让外部 agent（如 ChatGPT/Claude）经 MCP 受控读取个人数据

## 场景标签

`知识库管理` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L15: Omnesis syncs your email, messages, notes, calendars, tasks, contacts, files, health data, finances, meetings, phot
> L21: On top sits a built-in **agent**, in the web portal and the iOS and Android apps, that answers questions from your 

## 星数曲线

```mermaid
xychart-beta
    title "omnesis-dev/Omnesis 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 53 --> 82
    line [55, 59, 63, 65, 66, 69, 70, 71, 73, 75, 76, 78, 79, 80, 80]
```

2026-11-23 55 → 2026-12-22 80（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `72bc2606a022` · [字段定义](../../DATASET.md)*
