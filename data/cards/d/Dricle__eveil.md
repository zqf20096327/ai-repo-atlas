# Dricle/eveil

⭐ 13 · PHP · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Dricle/eveil) · [官网](https://eveil.cloud) · 个人维护

**自托管 B2B 冷启动营销 agent：输入产品网址自动找客户并发信**

以 Laravel/PHP 构建的 self-hosted 营销自动化应用：读取产品网站生成知识库，驱动冷邮件（自行发现公司与联系人、撰写序列、经自有邮箱 SMTP 发送并经 IMAP 读取回复）、LinkedIn/X/Bluesky/Instagram 社媒帖、SEO 文章、Reddit 回复建议、发布渠道清单与付费广告管理。内置聊天面板可调用同一批 agent，提供 API、MCP server 与 CRM webhook。AGPL-3.0，Docker 四容器部署，免费版不限邮箱与线索数；另有托管云版按量计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取产品网站与 GitHub 仓库自动建立知识库，全渠道共用
- 自带两个搜索引擎加 OpenStreetMap 的线索发现，无需付费数据 API
- 经自有邮箱 SMTP 发送并按 Message-ID 归组 IMAP 回复，含每邮箱退信熔断
- 提供 API 与 MCP server，webhook 对接 n8n/HubSpot/Pipedrive

## 适用场景

- 小团队无人手逐个查找和联系 B2B 潜在客户
- 统一管理多渠道内容发布并保持口径一致
- 用自有域名邮箱发冷邮件而不依赖共享发件池
- 自动生成社交媒体短帖与产品演示短视频草稿

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: Enter your product's website. Eveil reads it, works out who buys it, then
> L15: - **Cold email**, the core: finds the companies and the people at them, writes
> L122: - **Self-hosted and AGPL-3.0.** Four containers, five minutes, your data never

## 星数曲线

```mermaid
xychart-beta
    title "Dricle/eveil 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-21", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0442023c5800` · [字段定义](../../DATASET.md)*
