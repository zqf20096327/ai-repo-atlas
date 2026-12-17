# rssh-org/rssh

⭐ 542 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/rssh-org/rssh) · [官网](https://rssh.ofcoder.com/) · 组织维护 · 中文 README

**多平台 SSH 客户端：AI 读终端并给出可审批的命令**

基于 Rust/Tauri 的 SSH 客户端，覆盖桌面（macOS/Windows/Linux）、移动端（Android/iOS/HarmonyOS）、JetBrains 插件与 CLI，共享同一数据存储。功能包括密码/密钥/跳板机连接、Telnet、串口控制台、Docker/K8s 容器动态发现、SFTP、端口转发、会话录制、彩色命令块与终端插件。AI 部分读取终端输入输出并提出命令，由用户审批后执行；另提供 MCP 接口让本地 agent（如 Codex、Claude Code）使用已连接的 RSSH 终端。安装包从 Releases 及应用商店分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 读取终端并提出命令，用户审批后才执行，服务器端无需安装组件
- MCP 接口：本地 agent 可复用已连接的 RSSH 终端
- Docker/K8s 容器动态发现并打开临时 exec 终端
- 连接配置加密同步到用户自己的 GitHub 仓库，密钥存于系统钥匙串

## 适用场景

- 在手机和桌面之间同步管理同一批服务器连接
- 让 AI 代理排查登录失败等服务器问题
- 本地开发环境容器变动频繁时替代静态 IP 连接
- 在 JetBrains IDE 内嵌使用完整 SSH 工具窗口

## 场景标签

 · 领域:开发运维工具/终端

## 证据(README 行号)

> L5: **A genuinely different SSH client — built to fix the pain points everyone else ignored.**
> L19:  RSSH — ask a question, the AI proposes commands, you approve before they run
> L59: - **SSH** -- password, private key, SSH agent/Pageant, keyboard-interactive, jump host (ProxyJump)

## 星数曲线

```mermaid
xychart-beta
    title "rssh-org/rssh 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 522 --> 541
    line [523, 528, 529, 532, 536, 535, 534, 535, 536, 537, 538, 539, 540, 540]
```

2026-11-18 523 → 2026-12-17 540（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f54662127484` · [字段定义](../../DATASET.md)*
