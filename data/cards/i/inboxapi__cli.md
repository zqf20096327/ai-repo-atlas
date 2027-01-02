# inboxapi/cli

⭐ 14 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/inboxapi/cli) · [官网](https://inboxapi.ai) · 组织维护

**给 AI agent 分配专属邮箱的 MCP 桥接 CLI**

以 Rust 编写的 npm 分发 CLI，作为 AI 客户端与 InboxAPI 云服务之间的本地 STDIO 桥：通过 MCP 协议让 Claude Desktop、Claude Code、Gemini CLI、OpenCode、Codex 等 MCP 客户端为 agent 收发、回复、转发、搜索邮件。首次运行自动创建带独立地址的账号，无需运行邮件服务器或配置 SMTP。限制包括每周最多向 5 个唯一地址发送、不支持事务性/批量邮件用途；另有 CLI 子命令与面向 4 个编码 agent 的技能安装命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP STDIO 协议向任意兼容 AI 客户端暴露邮件收发/回复/转发/搜索能力
- 首次运行自动创建带独立邮箱地址的账号并本地存储凭证
- setup-skills 为 Claude Code、Codex CLI、Gemini CLI、OpenCode 安装 7 个邮件技能与钩子
- 提供 send-email/get-emails/search-emails 等 CLI 子命令，支持附件与 HTML 正文

## 适用场景

- 让编码 agent 通过邮件向你或他人发送任务报告
- 给 agent 一个可接收外部来信的专属收件箱
- 在 Claude Code 中用 /check-inbox、/compose 等技能管理邮件

## 场景标签

 · 领域:AI agent 工具/基础设施

## 证据(README 行号)

> L3: Give your AI agent its own personal email address. Send, receive, read, search, and reply to emails — right from Cla
> L23: The CLI acts as a local bridge between your AI client and the InboxAPI cloud service. It speaks the Model Context P
> L141: Installs InboxAPI skills for AI coding agents. Supports **Claude Code**, **Codex CLI**, **Gemini CLI**, and **Open

## 星数曲线

```mermaid
xychart-beta
    title "inboxapi/cli 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `04a9dd0cf109` · [字段定义](../../DATASET.md)*
