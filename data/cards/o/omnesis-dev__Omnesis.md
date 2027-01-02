# omnesis-dev/Omnesis

⭐ 121 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/omnesis-dev/Omnesis) · [官网](https://omnesis.dev) · 组织维护

**自托管的个人数字生活聚合索引：40+来源可搜索可追问**

将邮件、消息、笔记、日历、任务、文件、健康、财务、照片、浏览记录等 40 多种来源同步到自有机器上的统一搜索索引，搜索为关键词与语义混合排序，支持结构化过滤与对数值数据的 SQL 查询。内置人物图与引用图做跨平台实体归并与文档关联。门户与移动应用内置沙箱化 agent，可基于数据带引用回答；外部 agent 经 MCP/OAuth 接入，每种连接由用户批准并限定数据范围，答案可经隐私审查后发出。提供 shell 安装脚本、Homebrew/APT、Docker 及 iOS/Android 应用。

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

- 40+ 数据来源同步到本机统一索引，搜索支持关键词+语义混合排序与 SQL
- 人物图与引用图跨平台归并联系人、关联线程/附件/文档
- 内置沙箱 agent 带引用回答，也可经 MCP 接入 Claude、ChatGPT 等外部 agent
- 数据留存于自有网关，静态加密密钥由系统钥匙串或口令封存

## 适用场景

- 在本地聚合 Gmail、WhatsApp、Notion、Apple Health 等来源做统一检索
- 通过对话询问跨来源问题，如消费重建、人物近况、健康趋势
- 让 ChatGPT/Claude 经 MCP 读取个人数据并审计共享内容
- 在 Linux 服务器或 NAS 上以 Docker 自托管运行

## 场景标签

`知识库管理` `语义搜索` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: Omnesis syncs your email, messages, notes, calendars, tasks, contacts, files, health data, finances, meetings, phot
> L22: On top sits a built-in **agent**, in the web portal and the iOS and Android apps, that answers questions from your 
> L124: **External agents** reach Omnesis through one MCP endpoint, `/mcp`, with OAuth. You approve each connection and ch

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `3b97373b190b` · [字段定义](../../DATASET.md)*
