# rssh-org/rssh

⭐ 542 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rssh-org/rssh) · [官网](https://rssh.ofcoder.com/) · 组织维护 · 中文 README

**跨平台 SSH 客户端：为开发者提供 AI 命令辅助与终端管理**

基于 Rust/Tauri 的 SSH/Telnet/串口客户端，覆盖桌面、移动端与 JetBrains 插件。核心功能包括彩色命令块、Docker/K8s 容器动态发现、SFTP、端口转发、会话录制、密钥与配置的加密同步。AI 部分：AI 面板读取终端输入输出并提出命令、用户批准后执行；通过 MCP 让本地 agent（如 Claude Code）复用已连接的终端会话。安装方式为各平台安装包与应用商店分发，MIT 许可。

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

- AI 读取终端输入输出并提议命令，执行前需用户批准
- Docker 容器与 K8s Pod 动态发现并打开临时 exec 终端
- 命令与输出以彩色编码块渲染，本地渲染无远程依赖
- 支持 macOS/Windows/Linux/Android/iOS/HarmonyOS 及 JetBrains 插件

## 适用场景

- 在多平台设备上管理 SSH 连接、密钥与端口转发
- 让 AI 辅助分析终端输出并生成待批准的命令
- 动态发现本地开发环境中的 Docker 容器并直接连接
- 在 JetBrains IDE 内嵌使用同一套连接配置

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **A genuinely different SSH client — built to fix the pain points everyone else ignored.**
> L19:  RSSH — ask a question, the AI proposes commands, you approve before they run
> L27: ### 🤖 AI triage

## 星数曲线

```mermaid
xychart-beta
    title "rssh-org/rssh 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 531 --> 545
    line [532, 536, 535, 534, 535, 536, 537, 538, 539, 540, 542, 543, 544, 543, 542, 542]
```

2026-11-24 532 → 2026-12-23 542（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f87d7fdb652c` · [字段定义](../../DATASET.md)*
