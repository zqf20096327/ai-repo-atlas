# macro-inc/macro

⭐ 6,828 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/macro-inc/macro) · [官网](https://macro.com) · 组织维护

**团队一体化工作区：邮件/聊天/文档/任务/Agent/CRM 统一共享记忆**

面向团队的统一工作区，将邮件、消息、文档、任务、通话、agents、CRM 与数据库整合到单一界面，所有内容以 @link 连接并存储为双向图，共享团队级记忆。由约 15 人团队内部使用两年，基于 SolidJS 与 Rust 构建。提供网站、iOS 与 Android 应用；agent 可通过 MCP、API 或 SDK 接入，跨邮件、频道、任务、文档执行操作。README 未提供本地安装方式，仅提供网站注册与预约演示入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 邮件、消息、文档、任务、通话、agents、CRM、数据库统一界面与共享记忆
- 全部内容以双向图存储，跨对象 @link 引用
- agent 作为一等公民参与聊天、任务交接与 CRDT 文档协同编辑
- 邮件附件 PDF 的统一搜索工具（tools/MCP）供 agent 检索

## 适用场景

- 在一个工具里处理团队邮件、聊天与文档协作
- 从客服邮件一键创建任务并交接给 agent 处理
- 用自带 CRM 按 Company/Contact 聚合邮件与消息记录
- 让 agent 每日扫描频道并自动更新团队文档

## 场景标签

`知识库管理` `工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L17: Macro is the all-in-one workspace for you and your team. It unifies email + messages + docs + tasks + calls + agent
> L40: |Agents|Docs &rarr;|Use our models or your agents to work across Macro and automate tasks.|
> L114: - Agent native editing, powered by swarms of agents operating as peers in the CRDT collaboration system like human

## 星数曲线

```mermaid
xychart-beta
    title "macro-inc/macro 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 4701 --> 7021
    line [4894, 6204, 6236, 6257, 6279, 6302, 6315, 6330, 6352, 6365, 6381, 6403, 6417, 6424, 6435, 6453, 6505, 6544, 6567, 6591, 6616, 6653, 6706, 6745, 6775, 6797, 6828]
```

2026-11-07 4,894 → 2026-12-07 6,828（+1,934）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `3bf16675e598` · [字段定义](../../DATASET.md)*
