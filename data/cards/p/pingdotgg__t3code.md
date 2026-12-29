# pingdotgg/t3code

⭐ 114,019 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/pingdotgg/t3code) · [官网](https://t3.codes) · 组织维护

**开发者用统一界面远程控制多个编码 agent 的控制台**

开源的编码 agent 控制平面：在本机运行用户已登录的编码 agent（Claude Code、Codex、OpenCode、ACP 协议 agent 等），为它们提供统一线程界面。支持线程中途切换模型、跨 agent 交接任务；每个线程可用独立 Git worktree，一键查看 diff、提交、推送并开 PR。提供桌面端（macOS/Windows/Linux）、Web 端与 iOS/Android 应用，一台服务器同步所有客户端，可经局域网、Tailscale 或 T3 Connect 远程连接。需至少一个已安装并登录的 agent。源码 MIT 许可，商标另受限制。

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

- 统一控制多个编码 agent，支持线程内切换模型与 agent 间任务交接
- 驱动用户已有订阅的 agent，自身不转售 token
- 内置 Git：每线程独立 worktree，一键 commit/push/开 PR
- 桌面/Web/手机多端同步，支持局域网、Tailscale、T3 Connect 远程访问

## 适用场景

- 在手机上审批办公室电脑里编码 agent 的下一步操作
- 把 Claude 与 Codex 等多个编码 agent 收进一个界面管理
- 给每个任务线程独立 worktree 做 PR 评审

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  The open-source control plane for coding agents.
> L20: T3 Code runs the coding agents on your machine and gives them one fast interface. Start a thread at your desk, then
> L22: It works with Claude Code, Codex, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, GitHub Copilot, and a

## 星数曲线

```mermaid
xychart-beta
    title "pingdotgg/t3code 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 80791 --> 117039
    line [83811, 85204, 86834, 88214, 89402, 90212, 91061, 92524, 94861, 96190, 97321, 98347, 99547, 101192, 102128, 103774, 104701, 105564, 106436, 107659, 108653, 109695, 110769, 112016, 113111, 114019, 114019]
```

2026-11-30 83,811 → 2026-12-29 114,019（+30,208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0f6497aa82ff` · [字段定义](../../DATASET.md)*
