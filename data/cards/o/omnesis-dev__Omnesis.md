# omnesis-dev/Omnesis

⭐ 79 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/omnesis-dev/Omnesis) · [官网](https://omnesis.dev) · 组织维护

**自托管个人数据索引：聚合40+来源，本地搜索并供 agent 查询**

在自有机器上运行的数据网关，将邮件、消息、笔记、日历、文件、健康、财务等 40 多类来源同步为统一搜索索引，支持关键词与语义混合检索、结构化过滤及对数值数据的 SQL 查询。内置人物图谱与引用图谱实现跨平台同人合并与文档关联。提供沙盒化内置 agent（带引用回答）和通过 MCP/OAuth 接入外部 agent（Claude、ChatGPT 等）的通道，每个连接可限定数据范围，答案可经隐私审查。安装器支持 macOS/Linux，提供 Docker 部署路径，AGPL v3 许可，数据不上传至 Omnesis 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 40+ 数据来源同步为单一索引，混合关键词/语义检索与 SQL
- 人物图谱与引用图谱跨平台合并联系人与文档关联
- 沙盒内置 agent 带引用回答，外部 agent 经 MCP/OAuth 限权接入
- 数据与索引留在自有网关，静态加密，远程推理需显式允许

## 适用场景

- 用一个搜索框查询我的邮件、聊天记录和笔记
- 让 agent 回答跨来源的问题，如支出、健康趋势
- 把 ChatGPT/Claude 连到我自己的数据并审计共享内容
- 在本地/私有服务器上管理个人生活数据

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L15: Omnesis syncs your email, messages, notes, calendars, tasks, contacts, files, health data, finances, meetings, phot
> L21: On top sits a built-in **agent**, in the web portal and the iOS and Android apps, that answers questions from your 
> L113: **The built-in agent** is off until you give it a model. It can run entirely on a local model, on a cloud provider

## 星数曲线

```mermaid
xychart-beta
    title "omnesis-dev/Omnesis 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18"]
    y-axis "stars" 51 --> 80
    line [53, 55, 59, 63, 65, 66, 69, 70, 71, 73, 75, 76, 78, 78]
```

2026-11-19 53 → 2026-12-18 78（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e7bf67fc8f57` · [字段定义](../../DATASET.md)*
