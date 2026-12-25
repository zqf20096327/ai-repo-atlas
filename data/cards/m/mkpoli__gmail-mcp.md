# mkpoli/gmail-mcp

⭐ 12 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mkpoli/gmail-mcp) · [官网](https://gmail-mcp.mkpo.li) · 个人维护

**部署在 Cloudflare Workers 上的多账号 Gmail MCP 服务器**

将 Gmail 接入 Claude 及任意 MCP 客户端的远程 MCP 服务器，运行在用户自己的 Cloudflare Worker 上：支持搜索、读取、发送、回复全部、转发邮件，处理附件与内联图片，管理草稿、标签和线程，每个连接绑定一个 Google 账号，可同时服务多个账号。通过 OAuth 2.1 双向认证，refresh token 存放在用户自己的 Cloudflare 账户中。提供 24 个工具，读取设有字符与字节上限以控制上下文占用。部署约需十分钟，需 Cloudflare 与 Google 账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个部署同时接入多个 Google 账号，每连接绑定一个邮箱
- 支持发送、回复全部（含引用历史）、转发、附件与 cid: 内联图片
- RFC 2047/2231 编码支持中日文与 emoji，按字符集解码
- OAuth 2.1 动态客户端注册，refresh token 存于用户自有 Cloudflare 账户

## 适用场景

- 让 AI 助手同时搜索和回复工作与个人两个邮箱
- 在手机上通过 claude.ai 远程收发 Gmail
- 搭建自持 refresh token 的 Gmail MCP 服务以替代厂商托管连接器

## 场景标签

 · 领域:AI 基础设施/MCP 工具

## 证据(README 行号)

> L16: **gmail-mcp** connects Gmail to Claude and any other MCP client. It can **search and read** mail, **send and reply-
> L18: It runs as a remote server on **your own Cloudflare Worker**, so the same connection answers from Claude Code on a 

## 星数曲线

```mermaid
xychart-beta
    title "mkpoli/gmail-mcp 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-23", "2026-12-25"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-03 10 → 2026-12-25 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8a6590373316` · [字段定义](../../DATASET.md)*
