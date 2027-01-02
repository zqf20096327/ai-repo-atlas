# SimonSaysGiveMeSmile/SoA-Web

⭐ 14 · JavaScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/SimonSaysGiveMeSmile/SoA-Web) · [官网](https://soa-web-ten.vercel.app) · 个人维护

**自托管浏览器终端：远程运行和监控 AI 编码 agent**

一个自托管的基于浏览器的终端，通过 WebSocket 在 node-pty 之上流式传输真实 PTY shell 会话，使开发者可以从浏览器或手机运行和监控 Claude Code、Codex 等 AI 编码 agent。功能包括：可在重启后恢复的持久化标签页（目录、scrollback、agent 会话落盘）、用于跟踪各 agent 状态的 fleet manager、本地 agent 间协调文件（soa-bus/soa-meet/soa-work）、token 用量面板与预算告警、共享密码认证与 Cloudflare Quick Tunnel 手机配对。需要 Node.js >= 18；Vercel 只承载 SPA，PTY 服务器须自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- node-pty + xterm.js 的真实 PTY 终端，支持 vim/ssh/claude 等交互式 CLI
- 标签页持久化：重启后恢复目录、scrollback 与 agent 会话
- fleet manager 跟踪 agent 状态、上下文占用与卡住/需输入状态
- token 用量面板支持按会话/项目计费统计与预算节流

## 适用场景

- 在浏览器或手机上远程运行和监控 Claude Code 等 AI 编码 agent
- 单用户自托管部署管理多个 agent 会话组成的 fleet
- 通过 manager agent 读取并驱动其他 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: SoA-Web is a self-hosted, browser-based terminal that streams real shell (PTY) sessions over WebSocket, so developer
> L20: - **Fleet manager for AI agents.** A supervisor tracks every tab's status, context use and stuck/needs-input state;

## 星数曲线

```mermaid
xychart-beta
    title "SimonSaysGiveMeSmile/SoA-Web 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [15, 14, 14]
```

2026-12-03 15 → 2027-01-02 14（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `676972cac50a` · [字段定义](../../DATASET.md)*
