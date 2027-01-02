# woodchen-ink/czlmail

⭐ 10 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/woodchen-ink/czlmail) · [官网](https://www.czl.net/en/czl-mail) · 个人维护 · 中文 README

**跨平台 Stalwart JMAP 原生客户端：邮件/日历/通讯录/文件/笔记，带 MCP 与 AI 助手**

以 Tauri（Rust + 系统 WebView）实现的原生 JMAP 客户端，覆盖 Windows/macOS/Android/iOS，功能包含邮件（全文搜索、S/MIME、定时发送）、日历、通讯录、JMAP 文件存储与 Markdown 笔记。本地 SQLite 缓存配合单条 JMAP push 连接读取数据。内置本地 MCP 服务器（stdio 与 HTTP 两种传输）供 agent 读写邮件、日历、联系人等 11 类工具；AI 助手通过任意 OpenAI Responses API 兼容服务实现翻译、摘要与起草回复。Gmail/Outlook/IMAP 需自部署 czlmail-gateway（Docker 镜像）。桌面版才支持 MCP 与文件夹选择。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 服务器提供 11 个邮箱/日历/联系人工具，仅监听 loopback 并要求 token
- 兼容任意 OpenAI Responses API 的 AI 翻译、摘要与意图回复
- 本地 SQLite 缓存 + JMAP push（EventSource）保持数据最新
- 自部署网关将 Gmail/Outlook/IMAP 转为 JMAP，Docker 部署

## 适用场景

- 用原生客户端管理 Stalwart 等 JMAP 服务器的邮件与日历
- 让 Claude/Codex 等 agent 代为搜索、整理和发送邮件
- 通过自部署网关把 Gmail/IMAP 邮箱接入纯 JMAP 客户端
- 在邮件内一键翻译外文消息或按意图生成回复草稿

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Mail, calendar, contacts, files and notes on Windows, macOS, Android and iPhone, with a built-in MCP server and AI a
> L47: - **Agents can use your mailbox.** A local MCP server lets Claude, Codex and other agents read, search,
> L49: - **AI where you need it.** Plug in any OpenAI-compatible Responses API: translate or summarize a message,

## 星数曲线

```mermaid
xychart-beta
    title "woodchen-ink/czlmail 星数(近 5 点)"
    x-axis ["2026-10-18", "2026-10-31", "2026-11-06", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 4, 3, 10, 10]
```

2026-10-18 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `2907f40e419e` · [字段定义](../../DATASET.md)*
