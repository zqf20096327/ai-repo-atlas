# junnova/DeskPilot

⭐ 4 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/junnova/DeskPilot) · [官网](https://www.npmjs.com/package/deskpilot-cli) · 个人维护 · 中文 README

**手机远程控制桌面与 SSH 主机上的 AI 编码 Agent**

自托管的桥接服务：在本机运行 daemon，将 Antigravity、Codex、Claude Code 三个编码 Agent CLI 的会话聚合到一个 Web feed，用户通过扫码打开的零安装移动 PWA 监控任务、审批文件 diff、切换模型与推理力度、上传附件并接收锁屏推送（ntfy/Telegram/Bark/飞书）。复用本地已有 CLI 登录订阅，不需要 API key；公网访问经 Cloudflare/Pinggy 隧道或 Tailscale。前提是 Node.js >=20.10 且至少装有一个 Agent CLI；Antigravity 手机端发送依赖 agy CLI，桌面会话为实时流式查看。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 feed 聚合本地与 SSH 主机上的 Antigravity、Codex、Claude Code 会话
- 复用本地 CLI 订阅登录，无需 API key，100% 自托管
- 彩色 diff 审批卡片、只读 Git 变更审查、会话中实时切换模型与权限模式
- QR 扫码即开的移动 PWA 与 ntfy/Telegram/Bark/飞书推送深链

## 适用场景

- 出门时用手机监控并审批电脑上正在运行的 Agent 编码任务
- 在统一界面管理多台 SSH 主机上的多个 AI 编码会话
- 通过推送通知在任务完成或等待审批时及时介入

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: > **Control your AI coding agents from your phone — monitor, steer, and approve Antigravity, Codex, and Claude Code
> L11: > 100% local & self-hosted · Reuses your existing subscriptions (no API keys) · Zero-install mobile PWA via QR scan
> L25: - **Multi-Agent & SSH Hub**: Manage **Antigravity**, **Codex**, and **Claude Code** sessions across your local mach

## 星数曲线

```mermaid
xychart-beta
    title "junnova/DeskPilot 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-10 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `99d7762e7e51` · [字段定义](../../DATASET.md)*
