# omnesis-dev/Omnesis

⭐ 113 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/omnesis-dev/Omnesis) · [官网](https://omnesis.dev) · 组织维护

**自托管个人数据索引与搜索：统一检索40+数据源**

自托管服务，将邮件、消息、笔记、日历、任务、联系人、文件、健康、财务等 40 多个来源同步到自有机器上的一个搜索索引。搜索为混合模式：关键词与语义排序并存，支持结构化过滤与对数值数据的 SQL 查询；内置人物图与引用图做跨平台身份归并与文档关联。带沙箱化的内置 agent（基于用户数据回答并附引用），外部 agent（Claude、ChatGPT、Codex 等）可经 MCP 接入，由用户逐连接审批并限定数据范围，可选隐私审查。安装器支持 macOS/Linux，提供 Docker、Homebrew、APT、npm 与源码构建，Windows 仅可手动从源码运行。数据存留于用户自有的机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 40+ 数据源同步为一个本地索引，支持关键词+语义混合搜索与 SQL 查询
- 人物图归并跨平台身份，引用图关联邮件→附件→会议记录
- 内置 agent 与外部 agent 经 MCP 接入，逐连接审批与访问级别控制
- 本地模型或云端模型均可驱动 agent，数据默认留在自有机器

## 适用场景

- 用一个问题跨邮件、聊天、健康数据检索个人生活记录
- 让外部 AI agent 检索自己的对话历史并审计共享了哪些数据
- 在本地局域网或 NAS 上部署个人数据索引网关

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L13:  Index, search, and reason about your entire digital life. On machines you own, with the models you choose.
> L15: Omnesis syncs your email, messages, notes, calendars, tasks, contacts, files, health data, finances, meetings, phot
> L119: **The built-in agent** is off until you give it a model. It can run entirely on a local model, on a cloud provider
> L123: **External agents** reach Omnesis through one MCP endpoint, `/mcp`, with OAuth. You approve each connection and ch

## 星数曲线

```mermaid
xychart-beta
    title "omnesis-dev/Omnesis 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 61 --> 117
    line [65, 66, 69, 70, 71, 73, 75, 76, 78, 79, 80, 81, 84, 94, 110, 113]
```

2026-12-01 65 → 2026-12-30 113（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `c9278ef980c4` · [字段定义](../../DATASET.md)*
