# GramCrewHQ/telegram-mcp

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/GramCrewHQ/telegram-mcp) · [官网](https://gramcrew.com) · 组织维护

**让 Claude 等 MCP 客户端读取并回复 Telegram 聊天的本地网关**

以单个 Go 二进制分发的本地优先 Telegram MCP 网关，供 Claude 等 MCP 客户端读取、搜索用户选定的 Telegram 聊天并保存回复草稿。提供 CLI、桌面应用与云服务三种形态；本地核心在代码层面强制执行四类防护：多账号会话隔离、阻断已读回执、硬编码封禁登录验证码聊天、仅草稿写入。消息文本被标记为不可信数据，默认隐藏提示注入与密钥模式。需用户自行在 my.telegram.org 创建 api_id/api_hash。仅仓库内的核心与 CLI 开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号隔离：每账号独立会话、索引与聊天白名单
- 仅草稿写入（draft_reply），代码层面无法发消息或标记已读
- 本地规则过滤器隐藏提示注入与密钥文本（可关闭）
- 分发为静态 Go 二进制，另提供桌面应用与云托管形态

## 适用场景

- 让 Claude 读取我选定的 Telegram 群聊并起草回复
- 多账号场景下让 AI 精确指定用哪个账号操作
- 本地运行 MCP 网关，控制 AI 可访问的聊天范围

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **GramCrew** (`gramcrew`) is a local-first Telegram MCP gateway, distributed as a single Go binary and the GramCrew 
> L19: |**Clients**|Desktop and terminal MCP clients (stdio and local Streamable HTTP)|Desktop and terminal MCP clients (l

## 星数曲线

```mermaid
xychart-beta
    title "GramCrewHQ/telegram-mcp 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `55649d6517c7` · [字段定义](../../DATASET.md)*
