# matiasbattocchia/open-bsp-api

⭐ 765 · TypeScript · Unlicense · 推送 2027-01-01 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**面向企业的 WhatsApp/Instagram/TikTok 统一消息 API 平台**

多租户商业消息平台：将 WhatsApp、Instagram、TikTok、Telegram、Slack 的收发消息统一为 Postgres 表行，通过 PostgREST API、MCP 服务器、CLI（npm 包）与 Web UI 四种入口访问；支持发帖、评论回复、群发模板营销、指标统计、定时队列与 Webhook（签名、12 小时重试）。面向自营企业与服务提供商（可代客户接入账号）。内建轻量 AI agent 或经 chat-completions/responses 协议接外部 agent，架构上通信与 agent 逻辑解耦。提供托管版（Free/Pro）与自托管选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API：所有渠道消息同构，数据库每行即端点
- MCP 服务器 + Claude 插件：agent 可读取/回复消息、发帖、查询 API
- 11 个 MCP 工具含读写权限标注（MCP annotations）
- 多租户隔离：组织、成员、角色、API key 配合行级安全

## 适用场景

- 通过 API 或 webhook 收发三个平台的私信与评论
- 让 Claude/ChatGPT/Cursor 经 MCP 读取并回复客户消息
- 用 n8n 触发工作流，AI 节点带完整对话上下文回复
- 作为服务提供商代客户管理社交账号

## 场景标签

 · 领域:商业消息/社交媒体 API

## 证据(README 行号)

> L246: OpenBSP is a multi-tenant platform that connects accounts on WhatsApp,
> L262: - 🤖 **AI agents**: built in, or your own, with
> L297: > This project prioritizes a decoupled architecture between communication and

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 669 --> 769
    line [677, 678, 681, 684, 685, 686, 687, 688, 687, 688, 689, 709, 749, 756, 761, 761]
```

2026-12-04 677 → 2027-01-02 761（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6cb9f8f16657` · [字段定义](../../DATASET.md)*
