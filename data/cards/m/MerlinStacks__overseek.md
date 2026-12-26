# MerlinStacks/overseek

⭐ 29 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/MerlinStacks/overseek) · 组织维护

**自托管 WooCommerce 电商运营中枢仪表盘**

面向 WooCommerce 店铺的自托管运营平台，将订单、库存、发货追踪、客户沟通、邮件营销、分析与支持整合到单一工作区。数据通过 WordPress 插件同步到自有 PostgreSQL 后端，配合 Socket.IO 实时更新，支持拖拽自定义仪表盘与移动端 PWA。AI 能力以功能模块形式存在：收件箱 AI 草稿辅助与可选的 AI manager（账号功能门控）。提供 Docker Compose 部署、MCP server、CLI 与连接器插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 订单同步、库存与 BOM、采购单、缺货预测与供应链上下文
- 统一收件箱：实时聊天、邮件式回复、快捷回复与 AI 草稿辅助
- 邮件营销中心：flows、broadcasts、客户分群与发送日志
- MCP server、CLI 包与 WooCommerce 连接器的开发者入口

## 适用场景

- 把分散在多个 SaaS 的店铺运营数据收归自有服务器
- 在一个工作区处理订单履约、库存补货与客服对话
- 自建邮件营销流程与客户分群推送
- 搭建店铺数据分析与归因报表（CLV、cohort）

## 场景标签

 · 领域:电商/运营管理

## 证据(README 行号)

> L23: OverSeek is a self-hosted operations hub for WooCommerce stores. It syncs store data into your own PostgreSQL-backe
> L33: - **Inbox:** customer conversations, live chat, email-style replies, canned responses, AI draft assistance, unread 
> L36: - **Growth:** paid ads, reviews, SEO keywords, SEO content tools, product feeds, and optional AI manager features.

## 星数曲线

```mermaid
xychart-beta
    title "MerlinStacks/overseek 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-27 29 → 2026-12-26 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6b3cc957af8d` · [字段定义](../../DATASET.md)*
