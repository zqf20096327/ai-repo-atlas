# ni-c/imap-mcp

⭐ 10 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ni-c/imap-mcp) · [官网](https://imap-mcp.ni-c.de) · 个人维护

**给 MCP 客户端接入 IMAP 邮箱的 server：读信/检索/整理/存草稿，不可发信**

面向任意 IMAP 邮箱的 Model Context Protocol server，以 npm 包和容器镜像分发，供 Claude Code、Claude Desktop、Codex 等 MCP 客户端读取、检索、分文件夹整理邮件、保存附件并起草回复。关键安全机制：消息体以带随机 nonce 的标记围栏为不可信内容并逐行前缀标注、剥离零宽字符与方向覆盖符、解除 markdown 图片的跟踪 URL、报告欺骗性链接；服务器刻意不提供发信能力，写工具默认不注册（IMAP_READ_ONLY 默认 true），删除/移动操作经 MCP elicitation 弹窗交由人工确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个工具、支持 IMAP_ALLOW_TOOLS/IMAP_DENY_TOOLS 白名单过滤，过滤的工具完全不注册
- 消息体带随机 nonce 围栏为不可信内容，剥离零宽字符并解除跟踪图片链接
- 无发信工具，回复写入 Drafts 由用户自行发送；删除/移动需 elicitation 人工确认
- 返回 SPF/DKIM/DMARC 判定并带 forgeable 标记，可配置可信 authserv-id

## 适用场景

- 让 Claude Code/Claude Desktop 读取和检索自己的 IMAP 邮箱
- 在防提示注入的围栏下让 AI 处理收件箱邮件并起草回复
- 通过 mcp-hub 让 ChatGPT connectors、Cursor 等无法本地启动进程的客户端经 HTTP 访问邮箱

## 场景标签

 · 领域:AI 基础设施/MCP 工具

## 证据(README 行号)

> L15: A Model Context Protocol (MCP) server for any IMAP
> L19: Lets MCP clients like Claude Code, Claude Desktop or Codex read and search your mail, organise

## 星数曲线

```mermaid
xychart-beta
    title "ni-c/imap-mcp 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-07 10 → 2026-12-08 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `87e433e07805` · [字段定义](../../DATASET.md)*
