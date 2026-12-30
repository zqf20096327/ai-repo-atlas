# coding-by-feng/ai-agent-session-center

⭐ 98 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/coding-by-feng/ai-agent-session-center) · [官网](https://aasc.work) · 个人维护

**为 Claude Code 与 Codex 会话提供统一实时面板的工具**

Electron 桌面应用（亦可浏览器访问），通过注册 hook 脚本收集 Claude Code 与 Codex CLI 会话事件，经状态机与 WebSocket 推送到面板。功能包括实时终端（xterm.js，桌面/手机共享）、提示词队列、会话状态提醒、自动续跑（错误重试）、重启后工作区恢复、项目文件浏览与对话检索，另提供可选 3D 视图。支持 macOS/Windows/Linux 安装包、Node 源码运行及无头服务器部署。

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

- 实时终端由服务器持有，浏览器、桌面应用与手机共享操作
- 提示词队列支持单次/循环/定时发送，会话空闲时投递
- 过载、5xx、限流错误时自动发送 continue 重试
- 提供 macOS/Windows/Linux 安装包与无头服务器 tar 包

## 适用场景

- 同时管理多个 Claude Code / Codex 会话并收到需要介入的提醒
- 用手机查看并回复家里或服务器上正在运行的 agent 会话
- 重启后恢复此前的面板布局与会话

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **One dashboard for all your Claude Code and Codex sessions — see which agent needs you, work in live terminals, que
> L80: Claude Code / Codex → hook script (background, never blocks the CLI)

## 星数曲线

```mermaid
xychart-beta
    title "coding-by-feng/ai-agent-session-center 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-09", "2026-12-30"]
    y-axis "stars" 95 --> 99
    line [96, 97, 98, 98]
```

2026-12-01 96 → 2026-12-30 98（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `da552bfebdaf` · [字段定义](../../DATASET.md)*
