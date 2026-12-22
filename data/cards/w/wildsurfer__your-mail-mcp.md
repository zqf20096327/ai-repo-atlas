# wildsurfer/your-mail-mcp

⭐ 22 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/wildsurfer/your-mail-mcp) · [官网](https://github.com/wildsurfer/your-mail-mcp#readme) · 个人维护

**自托管只读 MCP 服务器：让 AI 搜索你所有 IMAP 邮箱**

以 MCP 服务器形式把 AI 应用连接到多个 IMAP 邮箱账户（Gmail、iCloud、Yahoo、Fastmail、Zoho、GMX 及自域名邮箱）。它用 mbsync 将邮件副本下载到本机并建立跨账户统一搜索索引，每 10 分钟同步新邮件，AI 应用对本地副本检索而非每次直连邮箱。只读：不能发送、删除或移动邮件；密码存于本地文件不进入聊天。需 Docker，支持手机端通过带口令保护的网址访问。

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

- 只读 MCP 服务器，支持任意 IMAP+密码/应用密码登录的邮箱
- 本地保存邮件副本并建立跨账户统一搜索索引，每 10 分钟增量同步
- 手机端访问：带自定义口令保护的网址，可注册到 Claude/ChatGPT
- 安装流程通过 AI 应用读取在线文档自动完成

## 适用场景

- 用 Claude/ChatGPT/Cursor 等应用自然语言搜索所有邮箱
- 在手机上向 AI 询问邮件中的信息（门牌密码、保修状态等）
- 邮件副本与密码保留在本地的自托管场景

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: Your Mail MCP is a self-hosted, read-only MCP server that connects AI to all
> L8: Codex or any other app that supports MCP.
> L70: Your Mail MCP keeps a copy of your mail on your computer and builds one search

## 星数曲线

```mermaid
xychart-beta
    title "wildsurfer/your-mail-mcp 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-15", "2026-12-22"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-23 21 → 2026-12-22 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `cdc1d65f5f73` · [字段定义](../../DATASET.md)*
