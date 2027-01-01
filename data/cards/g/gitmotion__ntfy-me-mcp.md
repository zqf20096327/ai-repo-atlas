# gitmotion/ntfy-me-mcp

⭐ 81 · TypeScript · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/gitmotion/ntfy-me-mcp) · [官网](https://npmjs.com/package/ntfy-me-mcp) · 个人维护

**让 AI agent 通过 ntfy 收发实时通知的 MCP 服务器**

TypeScript 编写的 Model Context Protocol 服务器，为 AI 助手提供通过 ntfy.sh 或自托管 ntfy 实例发送与获取通知的能力：支持 topic、标题、优先级、emoji 标签、markdown 自动检测、URL 自动生成 view 动作、图片附件、邮件投递与缓存消息过滤。面向使用 MCP 客户端的用户，可在任务完成、报错时推送提醒到手机/桌面。提供 npx、npm 全局安装、源码构建与 Docker 运行方式；npx 方式要求 Node.js 24 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发送与获取/过滤 ntfy 缓存消息双能力
- 自动检测 URL 生成 view 动作与 markdown 格式
- 支持公共 ntfy.sh 与自托管实例及 token 认证
- profiles 支持一个服务器条目连接多个 ntfy 服务器

## 适用场景

- AI agent 完成任务或出错时推送到我的手机
- 从 ntfy 主题中检索历史通知消息
- 让多个 AI 客户端共用同一套 ntfy 通知通道

## 场景标签

 · 领域:开发者工具/通知基础设施

## 证据(README 行号)

> L13: > A streamlined Model Context Protocol (MCP) server for sending and fetching notifications via the ntfy service (pu
> L43: ntfy-me-mcp provides AI assistants with the ability to send real-time notifications to your devices through the ntf

## 星数曲线

```mermaid
xychart-beta
    title "gitmotion/ntfy-me-mcp 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 76 --> 82
    line [77, 78, 79, 80, 81, 81]
```

2026-12-03 77 → 2027-01-01 81（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2d348c05f3f5` · [字段定义](../../DATASET.md)*
