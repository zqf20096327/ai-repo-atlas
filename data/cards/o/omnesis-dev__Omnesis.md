# omnesis-dev/Omnesis

⭐ 69 · TypeScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/omnesis-dev/Omnesis) · [官网](https://omnesis.dev) · 组织维护

**在自有设备上索引并检索全部个人数据的本地优先服务器**

自托管网关+采集器架构：将邮件、消息、笔记、日历、文件、健康、财务等 40 余类数据源同步到自有机器上的统一搜索索引，提供关键词与语义混合检索、结构化过滤与 SQL 查询。内置人物图与引用图做跨平台身份合并和文档关联。提供带引用回答的内置 agent（沙箱化、可走本地模型），外部 agent 经 MCP+OAuth 接入并按连接设定权限。AGPL v3 许可，安装脚本覆盖 macOS/Linux，Windows x64 需手动源码运行。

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

- 40 余类数据源同步为统一索引，关键词+语义混合检索与 SQL
- 人物图与引用图实现跨平台联系人合并与文档关联
- 沙箱化内置 agent 带引用回答，可完全本地模型推理
- 外部 agent 经单一 MCP 端点接入，OAuth + 逐连接权限与隐私审查

## 适用场景

- 把分散在 Gmail、WhatsApp、Apple Notes 等处的个人数据汇总到一个本地可搜索索引
- 用自然语言向自己的健康、消费、日程数据提问并获得带出处的回答
- 让 Claude Code 或 ChatGPT 经 MCP 以受控权限读取个人知识库
- 在自有服务器/NAS 上以 Docker 运行个人数据网关，不依赖第三方账户

## 场景标签

`知识库管理` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13:  Index, search, and reason about your entire digital life. On machines you own, with the models you choose.
> L19: On top sits a built-in **agent**, in the web portal and the iOS and Android apps, that answers questions from your 
> L136: One **gateway** holds everything: the document store, the search index, the analytics database, the people and ref

## 星数曲线

```mermaid
xychart-beta
    title "omnesis-dev/Omnesis 星数(近 15 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 24 --> 73
    line [44, 45, 28, 48, 50, 51, 52, 53, 55, 59, 63, 65, 66, 69, 69]
```

2026-11-01 44 → 2026-12-04 69（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `3f3546615174` · [字段定义](../../DATASET.md)*
