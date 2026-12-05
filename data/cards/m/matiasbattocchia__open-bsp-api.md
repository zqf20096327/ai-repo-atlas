# matiasbattocchia/open-bsp-api

⭐ 678 · TypeScript · Unlicense · 推送 2026-12-04 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**自托管的 WhatsApp/Instagram/TikTok 消息平台，供 AI 代理读写消息**

基于 Deno 与 Postgres（Supabase）的多租户消息平台，通过官方 WhatsApp 与 Instagram API 收发消息并存入数据库，每个数据库表即一个 PostgREST 端点。支持 webhook 事件推送、媒体文件解析（音频/图像/视频/PDF/CSV 等）、内置轻量级代理（MCP/SQL/HTTP 客户端、计算器工具）及通过 chat-completions 与 responses 协议接入外部代理。提供 Claude Code 插件、npx CLI、n8n 社区节点与 MCP server（OAuth 2.1 与 API key 两种认证），另有付费托管版与配套 React Web 界面项目。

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

- PostgREST over 数据库：每张表即端点，webhook 推送原始行数据
- MCP server 暴露 status/inbox/reply/publish/metrics/query/change 等工具
- 内置轻量代理与外部代理双路径（chat-completions/responses 协议）
- 多租户架构，数据按组织隔离并可导出迁移

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端代读代回 WhatsApp 消息
- 自托管管理多个组织的多渠道消息会话
- 用 n8n 工作流对接收到的消息触发自动回复
- 从 Twilio 等平台迁移现有 WhatsApp 集成

## 场景标签

 · 领域:消息/通信平台

## 证据(README 行号)

> L154: OpenBSP API is a multi-tenant platform that connects to the official WhatsApp
> L183: > This project prioritizes a decoupled architecture between communication and

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 609 --> 684
    line [629, 615, 641, 645, 647, 648, 650, 651, 652, 653, 654, 655, 659, 660, 661, 663, 667, 669, 672, 673, 677, 678]
```

2026-11-02 629 → 2026-12-05 678（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7ac0ab9009f7` · [字段定义](../../DATASET.md)*
