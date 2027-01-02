# coding-by-feng/ai-agent-session-center

⭐ 99 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/coding-by-feng/ai-agent-session-center) · [官网](https://aasc.work) · 个人维护

**为 Claude Code/Codex 会话提供统一仪表盘：终端、队列与恢复**

面向同时运行多个 Claude Code 或 Codex 编码会话的开发者的监控与操作面板。通过 hook 脚本捕获会话事件，经状态机与 WebSocket 推送到仪表盘，展示工作/等待/需审批等状态，提供浏览器、桌面应用（Electron）与手机端共享的 xterm.js 实时终端、提示词队列、闲置自动续跑、重启后工作区恢复、项目文件浏览与会话历史。macOS/Windows/Linux 提供安装包，也可从源码运行或部署无头服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hook→事件队列→状态机→WebSocket 的实时会话监控机制
- 浏览器/桌面/手机共享的服务端 xterm.js 终端，支持恢复、克隆、分叉
- 提示词队列支持一次性/循环/定时与链式发送，含限流自动续跑（3 次/30 分钟）
- Full/Lite 双版本与客户端模式，另提供 aasc 终端客户端与 systemd 无头服务

## 适用场景

- 同时开多个 Claude Code/Codex 会话时一眼看到哪个需要我处理
- 用手机在外出时查看并回复家电脑上的编码会话
- 在 VPS 上跑无头服务器，本地用 aasc 客户端附加会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **One dashboard for all your Claude Code and Codex sessions — see which agent needs you, work in live terminals, que
> L80: Claude Code / Codex → hook script (background, never blocks the CLI)
> L82:   → server (match event to session → state machine) → WebSocket → dashboard

## 星数曲线

```mermaid
xychart-beta
    title "coding-by-feng/ai-agent-session-center 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2027-01-01", "2027-01-02"]
    y-axis "stars" 96 --> 100
    line [97, 98, 99, 99]
```

2026-12-04 97 → 2027-01-02 99（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c464da1d2581` · [字段定义](../../DATASET.md)*
