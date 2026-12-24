# omnesis-dev/Omnesis

⭐ 81 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/omnesis-dev/Omnesis) · [官网](https://omnesis.dev) · 组织维护

**个人数据自托管索引与语义搜索引擎，带沙箱问答 agent**

将 40 余类个人数据源（邮件、消息、笔记、日历、健康、财务、照片、浏览记录等）同步到自托管机器上的统一索引，支持关键词+语义混合检索、结构化过滤与 SQL 查询，并构建人名合并的 people graph 与引用关联的 reference graph。内置沙箱 agent 可基于数据回答问题并附引用，也通过 MCP 端点接入 Claude、ChatGPT、Codex、OpenClaw 等外部 agent，每个连接需用户审批并限定数据范围。提供 macOS/Linux 安装脚本、Docker 部署、iOS/Android 应用与浏览器扩展；项目处于 alpha 阶段，许可证为 AGPL v3。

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

- 40+ 数据源同步为统一索引，支持混合检索、过滤与 SQL
- people graph 跨平台合并同一联系人，reference graph 关联线程/附件/文档
- 沙箱内置 agent（仅读写自身记忆与任务，无 shell/网络访问），答案附引用
- MCP 端点接入外部 agent，连接可审批并经隐私审查

## 适用场景

- 在本地机器上聚合搜索邮件、聊天、笔记、日历等全部个人数据
- 跨来源回答如消费统计、健康趋势、联系人近况等问题
- 让 Claude Code 或 ChatGPT 通过 MCP 只读访问个人索引
- 在 NAS/家庭服务器上自托管并保持数据不出本地

## 场景标签

`语义搜索` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L15: Omnesis syncs your email, messages, notes, calendars, tasks, contacts, files, health data, finances, meetings, phot
> L21: On top sits a built-in **agent**, in the web portal and the iOS and Android apps, that answers questions from your 
> L119: **The built-in agent** is off until you give it a model. It can run entirely on a local model, on a cloud provider

## 星数曲线

```mermaid
xychart-beta
    title "omnesis-dev/Omnesis 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 53 --> 83
    line [55, 59, 63, 65, 66, 69, 70, 71, 73, 75, 76, 78, 79, 80, 81, 81]
```

2026-11-25 55 → 2026-12-24 81（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `06892c675d22` · [字段定义](../../DATASET.md)*
