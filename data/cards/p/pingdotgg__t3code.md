# pingdotgg/t3code

⭐ 109,695 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pingdotgg/t3code) · [官网](https://t3.codes) · 组织维护

**从电脑或手机统一控制本机多个编程 Agent 的控制台**

T3 Code 定位为编程 Agent 的控制平面：在本机运行用户已登录的编程 Agent（如 Claude Code、Codex、OpenCode 等，兼容任何 ACP 协议 Agent），并以统一界面对其发起任务、切换模型、在线程中传递任务、审批命令。提供桌面、Web 与 iOS/Android 客户端，通过一台服务器同步各端线程；支持经局域网、Tailscale 或 T3 Connect 远程访问；内置 Git 功能，每个线程可在独立 worktree 中运行并一键提交、推送、开 PR。源码采用 MIT 许可，但商标与品牌不可随 fork 沿用。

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

- 统一控制多个已登录的编程 Agent，兼容任何 ACP 协议 Agent
- 桌面/Web/手机多端同步同一服务器上的线程
- 每个线程可使用独立 Git worktree，一键 commit/push/开 PR
- 支持局域网、Tailscale、T3 Connect 远程连接

## 适用场景

- 在手机上远程审批家里/公司电脑上 Agent 的下一步操作
- 在一个界面中管理并切换 Claude Code、Codex 等多个编程 Agent
- 在线程中途更换模型或让一个 Agent 把任务交给另一个 Agent
- 为 Agent 任务做隔离 worktree 与快捷 PR 流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  The open-source control plane for coding agents.
> L22: It works with Claude Code, Codex, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, and any ACP agent. If
> L28: - **Desktop, web, and phone.** One server, and every client shows the same threads. There are apps for iOS and Andr

## 星数曲线

```mermaid
xychart-beta
    title "pingdotgg/t3code 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 71223 --> 113192
    line [74720, 79334, 80856, 82098, 82875, 83811, 85204, 86834, 88214, 89402, 90212, 91061, 92524, 94861, 96190, 97321, 98347, 99547, 101192, 102128, 103774, 104701, 105564, 106436, 107659, 108653, 109695]
```

2026-11-25 74,720 → 2026-12-24 109,695（+34,975）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c177f4280cf6` · [字段定义](../../DATASET.md)*
