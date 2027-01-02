# fingergohappy/pigeon

⭐ 4 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/fingergohappy/pigeon) · 个人维护 · 中文 README

**为人与 AI Agent 设计的 Rust 原生邮件客户端（常驻守护进程）**

纯 Rust 单二进制邮件客户端：守护进程 + 薄 CLI + 可选外置 WebUI。面向 AI Agent 提供 JSON 输出、语义退出码、SSE 实时事件流与幂等发件队列，Agent 不接触凭据；面向人类提供 Mihomo 风格 WebUI、多账户统一视图、HTML 净化渲染、草稿流程与按需附件下载。支持 IMAP/SMTP、OAuth2（Google/Microsoft）、Gmail REST、Microsoft Graph 与 JMAP 后端，本地 SQLite FTS5 与远程双模式搜索。预编译二进制约 5 MB（Linux），提供 systemd/launchd 服务模板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 全命令支持 --json、语义退出码与 SSE 事件流，供 Agent 或脚本直接调用
- 支持 IMAP/SMTP、Gmail REST、Microsoft Graph 与 JMAP（RFC 8620/8621）多种后端
- SQLite FTS5 trigram 分词支持中日韩任意子串搜索
- 提供 Agent Skill（SKILL.md）与 systemd/launchd 服务模板

## 适用场景

- 让 AI Agent 或 shell 脚本通过 JSON CLI 收发邮件、监听新邮件
- 在树莓派/服务器上以常驻服务托管多账户邮箱
- 通过外置 WebUI 在浏览器/手机上管理 Gmail、Outlook 等邮箱

## 场景标签

 · 领域:效率工具/邮件

## 证据(README 行号)

> L5: **A lightweight, pure-Rust daemonized mail client built for both humans and AI agents.**
> L15: - **Millisecond Thin CLI + Structured JSON**: Every command supports `--json` and semantic exit codes (e.g., exit c
> L71: |`skills/pigeon/`|Standard Agent Skill (`SKILL.md`) for local Unix Socket CLI and remote HTTP JSON-RPC / `curl` wor

## 星数曲线

```mermaid
xychart-beta
    title "fingergohappy/pigeon 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-26 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c67b2fc60485` · [字段定义](../../DATASET.md)*
