# coding-by-feng/ai-agent-session-center

⭐ 97 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/coding-by-feng/ai-agent-session-center) · [官网](https://aasc.work) · 个人维护

**为 Claude Code/Codex 用户提供统一监控会话的仪表盘**

一个实时仪表盘，聚合本机上运行的 Claude Code 与 Codex CLI 会话：显示各 agent 的运行/等待/待批准状态并发出声音提醒，提供共享的实时终端、提示词队列、过载与限流时自动发送 continue、重启后恢复工作区布局。通过 hook 脚本采集事件，经服务器状态机与 WebSocket 推送到桌面应用（Electron）、浏览器或手机。安装方式包括各平台安装包、源码运行与无头服务器部署；依赖 Claude Code/Codex CLI 0.130+，macOS/Linux 需 jq。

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

- 通过 hook 脚本采集会话事件，经状态机与 WebSocket 推送到仪表盘
- 跨设备访问：手机浏览器、Android 应用、终端客户端 aasc、远程电脑配对
- 提示词队列支持一次性/循环/定时发送与静默时段
- 可选 3D 场景视图与 ten 种主题

## 适用场景

- 同时运行多个 Claude Code/Codex 会话时统一查看哪个 agent 需要处理
- 通过手机在局域网或 Tailscale 上回复会话中的提问
- 在无头 Linux 服务器上运行 agent 并从本地终端或浏览器接入
- 重启电脑后恢复此前的会话布局与房间分组

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **One dashboard for all your Claude Code and Codex sessions — see which agent needs you, work in live terminals, que
> L80: Claude Code / Codex → hook script (background, never blocks the CLI)
> L82:   → server (match event to session → state machine) → WebSocket → dashboard

## 星数曲线

```mermaid
xychart-beta
    title "coding-by-feng/ai-agent-session-center 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-12-02", "2026-12-03"]
    y-axis "stars" 92 --> 98
    line [94, 93, 95, 96, 97, 97]
```

2026-10-31 94 → 2026-12-03 97（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8609151a64d7` · [字段定义](../../DATASET.md)*
