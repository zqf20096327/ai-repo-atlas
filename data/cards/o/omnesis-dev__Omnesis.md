# omnesis-dev/Omnesis

⭐ 78 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/omnesis-dev/Omnesis) · [官网](https://omnesis.dev) · 组织维护

**本地优先的个人数据索引与搜索网关，支持 AI 问答**

自托管网关+采集器架构：同步 email、消息、笔记、日历、文件、健康、财务等 40+ 数据源到自有机器上的统一索引，提供关键词+语义混合搜索、结构化过滤与 SQL 查询，并构建人物图与引用图。内置 Agent 基于数据回答问题并附引用，也可经 MCP 端点接入外部 Agent（Claude、ChatGPT 等），按连接审批并限定访问级别，支持隐私审查。数据留在本地，账户可选。当前处于 alpha 阶段。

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

- 40+ 数据源同步为单一混合搜索索引（关键词+语义+SQL）
- 人物图跨平台归并同一联系人，引用图关联线程/附件/文档
- 内置沙箱 Agent 带引用作答，外部 Agent 经 OAuth MCP 接入并可配隐私审查
- 静态加密、设备级 scoped token、数据不出自有机器

## 适用场景

- 用一个问题跨邮件/消息/健康/账单数据源检索与统计
- 让 AI 基于个人历史数据回答问题并给出处
- 将自有 Agent（Claude Code/Codex 等）接入个人数据并控制其读取范围

## 场景标签

`知识库管理` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13:  Index, search, and reason about your entire digital life. On machines you own, with the models you choose.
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `e07076b35bce` · [字段定义](../../DATASET.md)*
