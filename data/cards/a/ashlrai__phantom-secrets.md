# ashlrai/phantom-secrets

⭐ 20 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ashlrai/phantom-secrets) · [官网](https://phm.dev/secrets) · 个人维护

**为 AI 编码代理防 API 密钥泄漏的本地代理与 MCP 工具**

Phantom Secrets 将 .env 中的密钥移入本地保险库，留下 phm_ 占位符；本地回环代理仅在匹配路由的 auth 头注入真实值，AI 编码代理（Claude Code、Cursor、Windsurf、Codex、Gemini CLI）只能读到占位符。提供 MCP server 供代理查询无值元数据、扫描日志中的凭证形状，并提供 phantom exec 透过代理运行命令。本机安装无需账号、DNS 或自定义 CA；保险库优先使用 OS 凭证存储，否则用加密文件。面向使用 AI 编码代理的开发者。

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

- phantom init 将 .env 值移入本地保险库并替换为 phm_ 占位符
- 本地 127.0.0.1 代理仅向匹配路由的 auth 头注入保险库值
- 内置 MCP server，代理可查状态/名称/日志扫描但不返回真实密钥
- 为 Claude Code、Cursor、Windsurf、Codex、Gemini CLI 提供一键配置命令

## 适用场景

- 使用 Claude Code/Cursor 等编码代理时防止 .env 密钥进入对话记录
- 扫描代理日志或 transcript 检查凭证泄漏痕迹
- 本地开发中让应用经代理拿密钥而仓库不留真实值

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Phantom Secrets replaces managed secrets in `.env` with `phm_` placeholders. Agents and apps read those placeholders
> L42: 4. **Connect your AI client.** Run `phantom setup --client claude`. Use `cursor`, `windsurf`, `codex`, or `gemini` 
> L95: - Claude Code, Cursor, Windsurf, Codex, and Gemini CLI each have a setup command.

## 星数曲线

```mermaid
xychart-beta
    title "ashlrai/phantom-secrets 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-10", "2026-12-21"]
    y-axis "stars" 19 --> 22
    line [20, 21, 20, 20]
```

2026-11-22 20 → 2026-12-21 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5ff2ebe86c35` · [字段定义](../../DATASET.md)*
